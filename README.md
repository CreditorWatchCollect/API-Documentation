# CreditorWatch Collect public API integration guide

## What is CreditorWatch Collect?

CreditorWatch Collect is an accounts receivable automation system that integrates with your accounting software and automates your payment collections process.

We provide direct integrations with major Enterprise Resource Planning (ERP) software like Xero, Myob, Quickbooks, Dyanmics 365, and Netsuite.

For custom integrations with other ERPs or bespoke/proprietary systems, our API provides endpoints for sending your financial data to us in the form of contacts, invoices, and credit notes.

## Key concepts

> As a business with invoices that have been issued to my customers but have not been paid within their payment terms, I need CW Collect to send a series of automated payment collection messages of increasing severity as the invoices age, so that I can focus on my business operations and not spend my time chasing overdue payment collection.

To achieve this, CW Collect requires some data from your financial system:

### Contacts

A contact may be an individual or a business, with a name, email address, and mobile and/or telephone number. They may also be thought of, and are often referred to as, an "account".

When an Australian Business Number (ABN) is provided, CW Collect can provide our industry leading Credit Score to inform your automation workflows by payment default risk.

Contacts have one or more invoices and credit notes that comprise the account balance:

### Invoices

Invoices are comprised of attributes like invoice number, issue date, due date, amount due, amount paid, and payment date.

They are not documents, such as a PDF file.

To mark an invoice as paid:

* Set the `status` to `paid`
* Assign a timestamp to the `paid_date` attribute
* Set the `amount_paid` to the `total_amount`
* Set the `amount_due` to 0

### Credit notes

Credit notes can be used to hold unallocated credit against an account that is not necessarily associated with a specific invoice.

The total credit amount will offset the total amount overdue until the credit note is marked as paid.

To mark a credit note as paid:

* Set the `amount_remaining` to 0
* Set the `status` to `paid`

### Automated payment collection reminders

Collect sends payment collection reminders daily at a configurable time of day based on the data we have at that moment in time.

For example, if you have your reminders configured to be sent at 4:30pm, Mon ~ Fri, as long as your reconciliation process is complete and the data has been pushed through to Collect by then, the automated payment collection reminders will be correct.

## Technical concepts

### Immutable identifiers

The `external_id` field in all API requests must be given a value from the source system that is a unique identifier which will never change over time.

It must not be given a value that is not unique in the source system, or that can change in the source system.

This may result in data duplication and unexpected behaviour that is difficult to troubleshoot and repair.

### Initial sync

Before Collect can begin sending automated payment collection reminders, you'll need to send your historic financial data to us.

You can either use the API itself to push the data through, or alternatively CSV imports can be arranged.

### Delta updates

An ideal integration would send data to us as soon as it changes at the source. If the source system has an event-driven architecture, or operates with webhooks, best results are achieved when driving API requests to Collect from those events.

In this ideal world, events from the source system can simply be transformed into Collect's data format and passed straight through without attempting to hold a local copy in an intermediary integration system:

```mermaid
sequenceDiagram
  Source System ->> Integration: Invoice created
  Note over Integration: Transform into CW Collect format
  Integration ->> CW Collect: Create invoice
```

* To accomodate this kind of "thin" integration that does not need to hold state locally, see our `upsert_by_external_id` endoints below.

Sometimes however the source system may not translate directly into Collect's concept of contacts, invoices, and credit notes, and some intermediary processing and storage may be required. In this case periodic polling may be necessary.

The shorter the polling interval the better, with the longest safe polling interval being 24 hours.

```mermaid
sequenceDiagram
  Note over Source System: Create invoice
  Integration ->> Source System: Check for new invoices
  Source System ->> Integration: Invoice
  Note over Integration: Store invoice
  Note over Integration: Transform invoice
  Integration ->> CW Collect: Create invoice
```

## Generating access tokens

When first signing up with CW Collect, there is an option to create an API key:

![I want to connect via API](images/i_want_to_connect_via_api.png)

It will prompt you to enter an application name, which can be any arbitrary value. You can create multiple application tokens:

![Enter application name](images/enter_application_name.png)

**IMPORTANT:** once your access token has been created, you must immediately save it securely while it is visible on the screen, as you will be unable to retrieve it again later. In this example, the access token is `fv31VkmzfUxt3elyLtav`: _(not an actual access token)_

![Your access token has been created](images/your_access_token_has_been_created.png)

To generate a new access token after signing up, first pull down the menu in the top-left of page, and select **Your details:**

![Your details](images/your_details.png)

From there, on the right next to the **Change password** link is **Access Tokens**. From there, the process is the same:

![Access tokens](images/access_tokens.png)

## Accessing the API

We provide a staging environment for testing integrations before going live in production, with different URLs for each.

Provide the ID of the CreditorWatch Collect organisation with all requests like:

* **Production:** `https://api.creditorwatchcollect.com.au/organisations/12345`
* **Staging:** `https://apistage.creditorwatchcollect.com.au/organisations/23456`

Note that organisation IDs are not interchangeable between production and staging, they are physically segregated systems with no possible means of data cross-contamination.

## Request headers

| Header    | Value |
| --------- | ----- |
| `Context` | `app` |
| `Accept`  | `application/vnd.creditorwatchcollect.com.au; version=1` |
| `Authorization` | `Token token="your auth token", email="your user email"` |
| `Content-Type` | `application/json` |

## Authentication

### Current token-based

To generate a new access token, log in, navigate to **My details -> Access Tokens**, and generate a new access token.

Provide this token with all API requests as the value for the `Authorization` header.

For example, if your auth token is `ced8cc9f20b0`, and your user's email address is `foo@bar.com`, the value for your `Authorization` header should be:

```
Token token="ced8cc9f20b0", email="foo@bar.com"
```

## Rate Limits

The API will accept up to 1,000 requests a minute for each unique auth token across all organisations. You will receive a 429 response with the message "too many requests" if you exceed the limit.

## Pagination

Endpoints that provide paginated responses will give details in the response headers:

* `Per-Page` - the no. of records returned per page
* `Total` - the total no. of pages

The `page` request parameter is human-indexed, starting at page 1. It can be excluded, which will default to the first page of results.

## Tags

Tag values may be provided as a simple string like `urgent`, or colon-separated key/value pairs like `region:north`.

For example, to assign the tags `urgent` and `statement_cycle:weekly`, they should be provided as an array of strings like:

```json
{
  "tags": [
    "urgent",
    "statement_cycle:weekly"
  ]
}
```

* Tags will be replaced with the provided values. 
* Any existing tags that are not present in the request will be removed.

## Resources

### Contacts

The `external_id` field in contacts requests is the unique immutable ID of the contact record from your source platform.

The `id` field in the contacts response is our internal ID, to be used with UPDATE requests.

#### Status strings

The following are valid values for the `status` field:

* active
* deleted


#### Create

To create a contact, POST a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/contacts`.

Sample request:

```json
{
  "contact": {
    "email": "foo@bar.com",
    "external_id": "ABC123",
    "mobile_number": "01 123456789",
    "first_name": "Samie",
    "last_name": "Padberg",
    "phone_number": "01 2345 6789",
    "registration_number": "12 345 678 901",
    "status": "active",
    "tags": [
      "statement_cycle:weekly"
    ],
    "tax_number": "12 345 678 901",
    "account_number": "ABC123"
  }
}
```

* **Name fields:** it is advised to use `first_name` and `last_name` for best results with **reminder templates**, which use `Dear {contact.first_name, fallback="valued customer"}`. This will prevent reminders being sent with "Dear valued customer".
    * Where first/last name is not applicable, the `name` field can be used, and the reminder templates should be updated to `Dear {contact.name, fallback="valued customer"}`
* **ABNs and CreditorWatch credit scores:** for Australian customers, **credit scores** will be shown when the contact's **ABN** is provided as either `registration_number` or `tax_number`

Sample response:

* **NOTE:** All datetimes are returned in user's local timezone.

```json
{
  "contact": {
    "created_at": "2023-10-27T10:50:47.821+11:00",
    "email": "foo@bar.com",
    "external_id": "ABC123",
    "id": 23456,
    "mobile_number": "01 123456789",
    "first_name": "Samie",
    "last_name": "Padberg",
    "phone_number": "01 2345 6789",
    "registration_number": "12 345 678 901",
    "status": "active",
    "tags": [
      "statement_cycle:weekly"
    ],
    "tax_number": "12 345 678 901",
    "updated_at": "2023-10-27T10:50:47.803+11:00",
    "account_number": "ABC123"
  }
}
```

#### Update

To update an existing contact, PUT a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/contacts/:id`, where `:id` is our internal ID as provided in the response to the POST request that created it.

Sample request:

* The update request structure is the same as when creating contacts

Sample response:

* The update response structure is the same as when creating contacts

#### Upsert

To update or create a contact, PUT a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/contacts/upsert_by_external_id`. The system tries to find and update the contact by the unique immutable `external_id` field. If the contact does not exist, a new contact is created.

Sample request:

* The upsert request structure is the same as when creating contacts

Sample response:

* The upsert response structure is the same as when creating contacts

### Contact notes

To fetch a contact's notes, make a GET request to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/notes`.

#### Required params

* `contact_id` - our internal ID as provided in the response to the POST request that created the contact.

#### Optional params

The notes endpoint is paginated, accepting an optional `page` request parameter which defaults to a value of `1` for the first page of results.

To filter notes for periodic delta updates, an optional `created_after` timestamp can be provided in ISO 8601 format.

#### Sample response

* **NOTE:** All datetimes are returned in user's local timezone.

```json
{
  "notes": [
    {
      "created_at": "2024-03-12T15:47:56.093+11:00",
      "id": 3,
      "message": "This is a note",
      "pinned_at": "2024-03-20T10:00:56.093+11:00",
      "resolvable": true,
      "resolved_at": "2024-04-01T12:30:06.053+11:00",
      "resolved_by_id": 147,
      "updated_at": "2024-04-01T12:30:06.053+11:00",
      "user": {
        "email": "dotty@bartell.com",
        "firstname": "Sydney",
        "id": 146,
        "lastname": "Lesch"
      },
      "resolved_user": {
        "email": "noma.grant@bernhard-bradtke.io",
        "firstname": "Van",
        "id": 147,
        "lastname": "Green"
      }
    }
  ]
}
```

### Invoices

The `external_id` field in invoice requests is the unique immutable ID of the invoice record from your source platform.

The `id` field in the invoices response is our internal ID, to be used with UPDATE requests.

#### Contact upsert behaviour

Contacts can be created using the contacts endpoint before creating invoices, but if the invoice's contact has not yet been created, a blank contact record will be created on invoice create/update/upsert operations, which must be updated with a contact update request.

The `external_contact_id` field is the unique immutable ID from your source platform of the invoice's contact record. It should correspond to the unique immutable `external_id` of the contact as provided to the contacts endpoints to create and update contacts.

* Invoice **create**:
    * The `external_contact_id` field is **required**
* Invoice **update**:
    * The `external_contact_id` field is **optional**
    * When not provided, the invoice will remain associated with the same contact
    * When provided, the invoice will be **re-attributed _(moved)_** to a new contact if different to the current contact.
* Invoice **upsert**:
    * when creating a new invoice for a new contact that hasn't yet been created, the `external_contact_id` field is **required**
    * when updating an existing invoice, the behaviour is the same as an **update**; `external_contact_id` is not required, but if provided with a value for a new contact the invoice will be moved to that new contact.

#### Status strings

The following are valid values for the `status` field: _(note, values are case-sensitive)_

* authorised
* deleted
* draft
* paid
* voided

#### Create

To create an invoice, POST a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/invoices`.

Sample request:

* Provide dates in ISO 8601 format. For example `2023-12-08`
* Provide money amounts as decimals. A value of `123.45` indicates $123.45 when the currency is `USD`.

```json
{
  "invoice": {
    "external_id": "your invoice ID alpha-numeric string",
    "external_contact_id": "ABC123",
    "status": "AUTHORISED",
    "invoice_number": "INV-123456",
    "currency_code": "USD",
    "currency_rate": 1.0,
    "amount_due": 123.45,
    "amount_paid": 123.45,
    "total_amount": 123.45,
    "date": "2023-12-08",
    "due_date": "2023-12-31",
    "paid_date": "2023-12-31",
    "tags": [
      "statement_cycle:weekly"
    ],
    "line_items": [
      {
        "external_id": "LI1234",
        "description": "Proident sunt fugiat nisi nostrud et amet nisi.",
        "item_code": "ABC234",
        "unit_amount": 250.00,
        "line_amount": 500.00,
        "quantity": 2.0
      }
    ]
  }
}
```

* **Date fields:** the `date` field corresponds to the date that the invoice was **issued**. The **reporting dashboard** uses this field to calculate useful metrics like **ADD**, **CEI**, and **DSO**.

Sample response:

* **NOTE:** All datetimes are returned in user's local timezone.

```json
{
  "invoice": {
    "id": 23456,
    "external_id": "your invoice ID alpha-numeric string",
    "external_contact_id": "ABC123",
    "invoice_number": "INV-123456",
    "status": "authorised",
    "overdue": true,
    "currency_rate": "1.0",
    "currency_code": "USD",
    "amount_due_cents": 12345,
    "amount_paid_cents": 0,
    "total_amount_cents": 12345,
    "date": "2023-12-01T00:00:00.000+11:00",
    "due_date": "2023-12-31T00:00:00.000+11:00",
    "paid_date": "2023-12-31T00:00:00.000+11:00",
    "disputed_at": "2023-12-10T00:00:00.000+11:00",
    "muted_at": "2023-12-10T00:00:00.000+11:00",
    "expected_payment_date": "2023-12-31T00:00:00.000+11:00",
    "tags": [
      "statement_cycle:weekly"
    ],
    "created_at": "2023-10-27T11:31:38.233+11:00",
    "updated_at": "2023-10-27T11:31:38.209+11:00",
    "contact": {
      "id": 34567,
      "external_id": "your conatct ID alpha-numeric string"
    },
    "line_items": [
      {
        "id": 45678,
        "external_id": "LI1234",
        "description": "Proident sunt fugiat nisi nostrud et amet nisi.",
        "item_code": "ABC234",
        "unit_amount": 250.00,
        "line_amount": 500.00,
        "quantity": 2.0,
        "created_at": "2023-10-27T11:31:38.233+11:00",
        "updated_at": "2023-10-27T11:31:38.209+11:00",
      }
    ]
  }
}
```

#### Update

To update an invoice, PUT a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/invoices/:id`, where `:id` is our internal ID as provided in the response to the POST request that created it.

* **NOTE:** a PUT request will _replace_ the invoice attributes, including its **line items**. This includes _removing_ any line items that are not included in the request payload.

Sample request:

* The update request structure is the same as when creating invoices

Sample response:

* The update response structure is the same as when creating invoices

#### Upsert

To update or create an invoice, PUT a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/invoices/upsert_by_external_id`, the system tries to find and update the invoice by the unique immutable `external_id` field. If the invoice does not exist, a new invoice is created.

Sample request:

* The upsert request structure is the same as when creating invoices

Sample response:

* The upsert response structure is the same as when creating invoices

### Credit notes

**Preamble:** credit notes in CW Collect simply add unassigned credit to the account that does not necessarily need to be associated with any specific invoice.

Contacts can be created using the contacts endpoint before creating credit notes. If the credit note's contact has not yet been created, a blank contact record will be created, which must be updated with a contact update request.

The `external_contact_id` field is the unique immutable ID from your source platform of the credit note's contact record. It should correspond to the unique immutable `external_id` of the contact as provided to the contacts endpoints to create and update contacts.

The `external_id` field in credit note requests is the unique immutable ID of the credit note record from your source platform.

The `id` field in the credit note response is our internal ID, to be used with UPDATE requests.

#### Status strings

The following are valid values for the `status` field:

* authorised
* deleted
* draft
* paid
* voided

#### Create

To create a credit note, POST a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/credit_notes`.

Sample request:

* Provide dates in ISO 8601 format. For example `2023-12-08`
* Provide money amounts as decimals. A value of `123.45` indicates $123.45 when the currency is `USD`.

```json
{
  "credit_note": {
    "amount_remaining": 123.45,
    "credit_note_number": "CN1234",
    "currency_code": "AUD",
    "currency_rate": 1.0,
    "date": "2023-12-20",
    "external_contact_id": "66dce15f-b33d-4acb-9c03-62f30e95f52e",
    "external_id": "6af463bb-47d4-49c7-bcae-4199142ccb98",
    "status": "authorised",
    "total_amount": 234.56
  }
}
```

Sample response:

* **NOTE:** All datetimes are returned in user's local timezone.

```json
{
  "credit_note": {
    "amount_remaining": 123.45,
    "created_at": "2023-12-20T15:47:20.501+11:00",
    "credit_note_number": "CN1234",
    "currency_code": "AUD",
    "currency_rate": "1.0",
    "date": "2023-12-20T00:00:00.000+11:00",
    "external_contact_id": "66dce15f-b33d-4acb-9c03-62f30e95f52e",
    "external_id": "6af463bb-47d4-49c7-bcae-4199142ccb98",
    "id": 1,
    "organisation_id": 2,
    "status": "authorised",
    "total_amount": 234.56,
    "updated_at": "2023-12-20T15:47:20.501+11:00",
    "contact": {
      "created_at": "2023-12-20T15:47:20.397+11:00",
      "email": "toto@toto.fr",
      "external_id": "66dce15f-b33d-4acb-9c03-62f30e95f52e",
      "id": 1,
      "mobile_number": "01 123456789",
      "name": "Name of the contact",
      "phone_number": "01 2345 6789",
      "registration_number": "12 345 678 901",
      "status": "active",
      "tax_number":  "12 345 678 901",
      "updated_at": "2023-12-20T15:47:20.397+11:00"
    }
  }
}
```

#### Update

To update a credit note, PUT a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/credit_notes/:id`, where `:id` is our internal ID as provided in the response to the POST request that created it.

Sample request:

* The update request structure is the same as when creating credit notes

Sample response:

* The update response structure is the same as when creating credit notes

#### Upsert

To update or create a credit note, PUT a JSON payload to `https://api.creditorwatchcollect.com.au/organisations/:organisation_id/credit_notes/upsert_by_external_id`, the system tries to find and update the credit note by the unique immutable `external_id` field. If the credit note does not exist, a new credit note is created.

Sample request:

* The upsert request structure is the same as when creating credit notes

Sample response:

* The upsert response structure is the same as when creating credit notes
