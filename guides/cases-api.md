---
title: "Debt Collection Cases"
description: "Send your debt collection cases to TalkPilot from your own system"
---

Send your cases to TalkPilot from your own collection system, one at a time or up to 500 per request,
instead of uploading a file. Every case goes through the same check as a file import. Afterwards the
cases are in the dashboard under **Inkasso** and can be used in campaigns and for incoming calls.

If a voice agent should look up cases in your own system during a call instead, see the
[Case Data API](/guides/case-data-api).

## What you need

- **Debt collection enabled** for your organization.
- The **ID of your organization** and an **API key** with the permissions `cases:read` and `cases:write`. You get both from the TalkPilot team.

For these endpoints, an API key only works in the organization it was created for, and only if it is not
restricted to single agents. With a Dashboard login, the same roles as in the dashboard apply:
`super_admin`, `dev_admin` and `client_admin` can write, all members of the organization can read.
Connected apps such as [Claude](/guides/claude) have no access.

## Endpoints

| Endpoint | What it does |
|----------|--------------|
| `POST /v1/organization/{orgId}/cases` | Create or update 1 to 500 cases |
| `POST /v1/organization/{orgId}/cases/validate` | The same check, nothing is saved |
| `GET /v1/organization/{orgId}/cases` | List cases, filter by `status` and `updated_since` |
| `GET /v1/organization/{orgId}/cases/{caseNumber}` | One case with its status, the agreement made on the phone and the contact block |
| `POST /v1/organization/{orgId}/cases/{caseNumber}/settle` | Mark a case as settled |

Cases cannot be deleted through the API. Your team does that in the dashboard.

## Send cases

```bash
curl -X POST "https://api.talkpilot.io/v1/organization/YOUR_ORGANIZATION_ID/cases" \
  -H "X-API-Key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d @cases.json
```

`cases.json` with two invented cases. The second one has two mistakes:

```json
{
  "cases": [
    {
      "case_number": "IK-2045-1187",
      "salutation": "Frau",
      "first_name": "Erika",
      "last_name": "Musterfrau",
      "date_of_birth": "1984-06-21",
      "mobile_number": "+491711234567",
      "email": "erika.musterfrau@example.com",
      "street": "Musterstraße",
      "house_number": "12a",
      "postcode": "10115",
      "city": "Berlin",
      "country": "DE",
      "creditor": "Beispiel Versand GmbH",
      "reason": "Order of 3 March 2026",
      "contract_date": "2026-03-03",
      "invoices": [
        { "number": "R-1001", "date": "2026-03-05" }
      ],
      "open_amount": 184.5,
      "principal": 140,
      "interest": 4.5,
      "dunning_fees": 10,
      "collection_fees": 30,
      "amount_date": "2026-12-01",
      "due_since": "2026-04-15",
      "payment_reference": "20451187"
    },
    {
      "case_number": "IK-2045-1188",
      "company": "Muster Bau GmbH",
      "landline_number": "+49301234567",
      "email": "buchhaltung",
      "postcode": "20095",
      "city": "Hamburg",
      "creditor": "Beispiel Versand GmbH",
      "open_amount": 920,
      "principal": 900
    }
  ]
}
```

The answer:

```json
{
  "created": 1,
  "updated": 0,
  "reopened": 0,
  "rejected": 1,
  "rejected_cases": [
    {
      "index": 1,
      "case_number": "IK-2045-1188",
      "errors": [
        {
          "field": "email",
          "reason": "invalid_email",
          "message": "Must be an email address",
          "value": "buchhaltung"
        },
        {
          "field": "open_amount",
          "reason": "sum_mismatch",
          "message": "The items minus amount_paid do not add up to open_amount",
          "value": { "sum": 900, "open_amount": 920 }
        }
      ]
    }
  ],
  "ignored_custom_fields": []
}
```

- Valid cases are saved, the others are reported, both with status `200`. **Always read `rejected`.**
- `index` is the position in your list, starting at 0. `errors` contains **all** mistakes of a case, so you can fix them in one go.
- `updated` counts every case that already existed, also when nothing was different.
- `400` means that the structure is wrong: no list, more than 500 cases, an unknown field, or a list where a single value belongs. Then nothing is saved.
- `409 CONFLICT` means that another request is changing the same cases at the same moment. Nothing was saved, send the request again.

### Which case is meant

The **case number** decides, and only its digits count: `IK-2045-1187` and `20451187` are the same case. If
a case with these digits exists, it is updated, otherwise it is created. If a case number appears twice in
one request, the last one counts and the others are reported as `duplicate`.

### What happens to an existing case

- **Only fields with a value are changed.** A field that is missing, `null` or empty keeps what is stored.
- **Sending the same request twice changes nothing** the second time. If you leave out `amount_date`, it is set to the day you send the case. The same case sent again on another day then counts as changed, see [`updated_since`](#read-cases).
- A **settled** case is opened again (`reopened`). Do not send cases that are closed in your system.
- An **agreement made on the phone** and the status that comes with it stay as they are.
- `do_not_contact: true` sets the contact block. `false` does not lift it, your team does that in the dashboard.
- `notes` are added as a new line, unless the same text is already there.

## Fields

`case_number` is always required, and `open_amount` for every new case.

| Field | Meaning | Accepted values |
|-------|---------|-----------------|
| `case_number` | Case number | Up to 60 characters, at least one digit |
| `salutation` | Salutation | `Herr` or `Frau` |
| `first_name`, `last_name`, `company` | Name of the person or company | Text |
| `date_of_birth` | Only used to check a caller. **Never returned by the API** | `YYYY-MM-DD` |
| `mobile_number`, `landline_number` | Phone numbers | Best with country code, for example `+491711234567`. Spaces, brackets and the `(0)` in `+49 (0)171 1234567` are removed. A leading `0` counts as Germany. If `country` is another country, the country code is required |
| `email` | Email address | One address |
| `do_not_contact` | Contact block: no calls to this person | `true` or `false` |
| `street`, `house_number`, `postcode`, `city` | Address | Text. Send the postcode as text, so that a leading zero is kept |
| `country` | Country of the address | Two letters. Empty counts as Germany |
| `creditor` | Who the money is owed to | Text |
| `reason` | What the claim is about | Up to 500 characters |
| `contract_date` | Date of the contract | `YYYY-MM-DD` |
| `invoices` | Up to 50 invoices | List of `{ "number": "R-1001", "date": "2026-03-05" }` |
| `open_amount` | Amount still open | Number of 0 or more, with a point: `184.50` |
| `principal`, `interest`, `dunning_fees`, `collection_fees`, `expenses`, `chargeback_fees` | What the open amount consists of | Numbers of 0 or more |
| `amount_paid` | Already paid | Number of 0 or more |
| `amount_date` | Date the amounts were calculated. Send it with every case if you use `updated_since` | `YYYY-MM-DD`. Without it, the day you send the case |
| `due_since` | Date the claim became due | `YYYY-MM-DD` |
| `risk_level` | Risk level in your system | Text |
| `iban` | Account to pay to, if it differs from the one in the settings | Text |
| `payment_reference` | Reference for the payment | Text |
| `installment_plan` | Installment plan in **your** system | Object, see below |
| `notes` | Note for your team | Text |
| `custom` | Your own columns of the case list | Object with the key of the column, for example `{ "branch": "Nord" }` |

**Sum.** If a case contains one of the items (`principal` to `chargeback_fees`), all items together minus
`amount_paid` must be `open_amount`, with a tolerance of 0.01. Missing items count as 0.

**Installment plan.** `payment_method` (text), `installment_count`, `installment_amount`, `next_due_date`,
`amount_paid` and `state` (`active`, `cancelled` or `paid`). All of them are optional.

**Own columns.** Your team creates them in the dashboard when importing a file. The key is the name in
lower case with underscores, for example `mahnstufe` for „Mahnstufe“. Keys that do not exist are not saved and are
listed in `ignored_custom_fields`.

## Reasons for a rejection

| `reason` | Meaning |
|----------|---------|
| `required` | The field is missing |
| `too_long` | More characters than allowed |
| `invalid_amount`, `invalid_number` | Not a number, or below 0 |
| `invalid_date` | Not an existing date in the form `YYYY-MM-DD` |
| `invalid_phone_number` | Not a phone number |
| `missing_country_code` | A number without country code, although `country` is not Germany |
| `invalid_email`, `invalid_country`, `invalid_boolean` | Not an email address, no country code of two letters, neither true nor false |
| `invalid_invoices` | More than 50 invoices, or a date that cannot be read |
| `invalid_installment_plan` | A value of the installment plan cannot be read |
| `sum_mismatch` | The items do not add up to `open_amount`. `value` shows both |
| `duplicate` | The same case number appears again further down in the request |

## Read cases

```bash
curl "https://api.talkpilot.io/v1/organization/YOUR_ORGANIZATION_ID/cases/20451187" \
  -H "X-API-Key: YOUR_API_KEY"
```

The answer, here with an agreement made on the phone:

```json
{
  "id": "7b8c9d0e-1f2a-4b3c-8d4e-5f6a7b8c9d0e",
  "status": "installment_plan",
  "status_since": "2026-12-10T09:12:00Z",
  "settled_at": null,
  "case_number": "IK-2045-1187",
  "salutation": "Frau",
  "first_name": "Erika",
  "last_name": "Musterfrau",
  "company": null,
  "mobile_number": "+491711234567",
  "landline_number": null,
  "email": "erika.musterfrau@example.com",
  "do_not_contact": false,
  "street": "Musterstraße",
  "house_number": "12a",
  "postcode": "10115",
  "city": "Berlin",
  "country": "DE",
  "creditor": "Beispiel Versand GmbH",
  "reason": "Order of 3 March 2026",
  "contract_date": "2026-03-03",
  "invoices": [
    { "number": "R-1001", "date": "2026-03-05" }
  ],
  "open_amount": 184.5,
  "principal": 140,
  "interest": 4.5,
  "dunning_fees": 10,
  "collection_fees": 30,
  "expenses": null,
  "chargeback_fees": null,
  "amount_paid": null,
  "amount_date": "2026-12-01",
  "due_since": "2026-04-15",
  "risk_level": null,
  "iban": null,
  "payment_reference": "20451187",
  "installment_plan": null,
  "notes": null,
  "custom": {},
  "agreement": {
    "source": "inbound_call",
    "agreed_at": "2026-12-10T09:12:00Z",
    "promised_amount": null,
    "pay_by": null,
    "installment_count": 3,
    "installment_amount": 61.5,
    "first_installment_amount": 61.5,
    "last_installment_amount": 61.5,
    "first_due_date": "2027-01-01",
    "installment_fee": 0,
    "total_amount": 184.5,
    "payment_method": "direct_debit",
    "iban": "DE00123456780123456789",
    "account_holder": "Erika Musterfrau"
  },
  "last_contact_at": "2026-12-10T09:12:00Z",
  "created_at": "2026-12-01T06:00:00Z",
  "updated_at": "2026-12-10T09:12:00Z"
}
```

Use the digits of the case number in the address.

| `status` | Meaning |
|----------|---------|
| `open` | Open |
| `callback` | A callback was agreed |
| `promised` | The person promised to pay |
| `installment_plan` | An installment plan was agreed |
| `disputed` | The person disputes the claim |
| `settled` | Settled |

To pick up what changed since your last request, for example agreements made on the phone, use the list:

```bash
curl "https://api.talkpilot.io/v1/organization/YOUR_ORGANIZATION_ID/cases?updated_since=2026-12-10T00:00:00Z&limit=100" \
  -H "X-API-Key: YOUR_API_KEY"
```

**Send `amount_date` with your cases if you use `updated_since`.** Without it, every case gets the current day
as its date. If you then deliver the same cases every night, all of them count as changed and the list returns all of them.

The list works like every other list of the API, see [Pagination](/guides/pagination). It contains the same
fields, except `iban` and `account_holder` of the agreement: the account of a direct debit agreed on the phone is
only returned for a single case. Personal data of a case is removed 90 days after it was settled.

## Settle a case

```bash
curl -X POST "https://api.talkpilot.io/v1/organization/YOUR_ORGANIZATION_ID/cases/20451187/settle" \
  -H "X-API-Key: YOUR_API_KEY"
```

```json
{
  "case_number": "IK-2045-1187",
  "status": "settled",
  "changed": true
}
```

`changed` is `false` if the case was settled before. A settled case is no longer called.

## Large numbers of cases

- One request takes up to 500 cases. For 50,000 cases you need 100 requests.
- Send them one after the other, not in parallel. The [rate limit](/guides/rate-limiting) is 60 requests per minute and 1,000 per hour.
- Use `/cases/validate` with a few cases while you build the connection. It checks everything and saves nothing.
