---
title: "Call Reports"
description: "Build the endpoint that receives a report about every call on a debt collection case"
---

# Call Reports

After every call about a case, TalkPilot sends one report to your system: what was discussed, what was agreed and whether
someone needs to call back. This page describes the request you receive and the answers we expect. The format is the same
for every customer.

You enter the connection yourself in the dashboard: see [Set up the connection](#set-up-the-connection). If something is unclear,
write to [support@talkpilot.io](mailto:support@talkpilot.io).

## Set up the connection

An admin of your organization (`client_admin`) can do this, and so can the TalkPilot team. Debt collection must be enabled for
your organization. Users with the role `client_employee` do not see the setup.

In the dashboard, open **Collection cases**, then **Settings**, and go to **Call reports to your system**.

1. Enter the **complete address** of your endpoint (`https` only, publicly reachable) and the **login**: either a fixed access
   token, or token address, client ID and client secret for OAuth 2.0 (client credentials).
2. Choose whether reports include the **transcript** and the link to the **recording**. Both are on by default.
3. **Save connection**, then **Send test report**. Your endpoint has to answer the [test report](#test-report) with `2xx`.
4. Turn on **Send reports**. This is only possible after a test report has arrived.

The login is stored encrypted and never shown again.

**If you change the address or the login, send a new test report.** Until it has arrived, reports that are switched off cannot be
switched on. If the new address leads to a different server (scheme, host or port), you also have to enter the login again, and
the reports are **switched off** until a test report has arrived there. Reports that are waiting stay in the queue in the
meantime, for up to 72 hours.

**Limits for test reports:** 20 per hour and person, 40 per hour for the whole organization.

## Request

```http
POST /your/path HTTP/1.1
Host: api.example.com
Authorization: Bearer <token>
Content-Type: application/json
```

- The body is one JSON object in UTF-8, one report per request.
- Redirects are not followed. Enter the final address.
- Your endpoint has 15 seconds to answer. Store the report first and process it afterwards.

A report is sent after the call has been evaluated, usually within a few minutes. You receive reports about calls that belong
to a case. Outbound campaign calls are only reported if we reached the right person. The one exception is a call in which someone
asked not to be called again: you then receive a [report that says only that](#do-not-call-requests).

## Fields

Every field is always present. A value that does not apply is `null`. Ignore fields you do not know: we may add new ones.

| Field | Type | Meaning |
|---|---|---|
| `anrufId` | string | Unique ID of the call. Use it to detect [duplicates](#duplicates-and-order). |
| `aktenzeichen` | string | Case number, as stored on the case |
| `richtung` | string | `eingehend` (the person called) or `ausgehend` (we called) |
| `gespraechBeginn` | string | Start of the call, ISO 8601 with offset, time zone Europe/Berlin |
| `dauerSekunden` | number | Duration in seconds |
| `anrufergebnis` | string | Outcome of the call, see [below](#outcome) |
| `identitaetBestaetigt` | boolean | `true` if the person confirmed their identity in the call. With `false`, the case was only looked up, or the report is only a [do-not-call request](#do-not-call-requests). |
| `anruferName` | string or null | Name of the person, if known |
| `phoneNumber` | string or null | Phone number of the person. `null` if the number was withheld. |
| `callbackNumber` | string or null | Number for the requested callback |
| `callbackPreferredText` | string or null | When the person can be reached, in their own words |
| `zusammenfassung` | string or null | Summary, up to 2,000 characters |
| `fallstatus` | string or null | Status of the case after the call: `offen`, `rueckruf`, `zugesagt`, `ratenplan`, `bestritten` or `erledigt`. `null` if the case is stored in your system only. |
| `vereinbarung` | object or null | Agreement made **in this call**, see [below](#agreement). An earlier agreement is not repeated. |
| `bankverbindung` | object or null | Bank details for a direct debit, see [below](#bank-details) |
| `kontaktsperre` | boolean | Outbound campaign calls only: `true` if the person asked in this call not to be called again. Always `false` for inbound calls, see [below](#do-not-call-requests). |
| `transkript` | string or null | Transcript, one line per statement with the speaker. `null` if switched off. |
| `audioUrl` | string or null | Address of the recording. `null` if switched off or if there is no recording. |

### Outcome

| `anrufergebnis` | Meaning |
|---|---|
| `selbst_beantwortet` | The agent handled the request |
| `anruf_weitergeleitet` | The call was transferred to an employee |
| `rueckruf_vereinbart` | A callback was agreed |
| `anruf_abgebrochen` | The person hung up or there was no conversation |
| `ergebnis_unklar` | The request remained open |

### Agreement

| Field in `vereinbarung` | Type | Meaning |
|---|---|---|
| `anzahlRaten` | number or null | Number of instalments |
| `ratenhoehe` | number or null | Amount per instalment in euros |
| `ersteFaelligkeit` | string or null | First due date, `YYYY-MM-DD` |
| `zahlungsart` | string or null | `LASTSCHRIFT` (direct debit) or `UEBERWEISUNG` (bank transfer) |
| `zugesagterBetrag` | number or null | Amount the person promised to pay, in euros |
| `zahlungBis` | string or null | Date by which they promised to pay, `YYYY-MM-DD` |

If we look up cases in your own system, you already received an instalment agreement
[during the call](/guides/case-data-api#installment-agreements): `vereinbarung` is the same agreement, not a second one, and you
recognize it by the same call ID (`anrufId` here, `call_id` there).

### Bank details

`bankverbindung` is only filled if the person wanted a direct debit in this call.

| Field in `bankverbindung` | Type | Meaning |
|---|---|---|
| `iban` | string | IBAN of the person |
| `kontoinhaber` | string or null | Account holder |
| `gespeichert` | boolean | `true`: the direct debit was agreed. `false`: the person wanted it, but it could not be completed in the call. Please check it with them. |
| `neueIban` | string or null | The person asked for a different account later in the call, but it was not saved. Check it before you collect. `null` if that did not happen. |

Example with `neueIban`: the direct debit was agreed for the first account, then the person named another one.

```json
"bankverbindung": {
  "iban": "DE89370400440532013000",
  "kontoinhaber": "Erika Mustermann",
  "gespeichert": true,
  "neueIban": "DE75512108001245126199"
}
```

IBANs appear only here. In `transkript` and `zusammenfassung` they are replaced by `[IBAN]`.

### Do-not-call requests

`kontaktsperre` is only set for outbound campaign calls (`richtung` is `ausgehend`). If the person calls in (`eingehend`) and asks
not to be called again, the field is still `false`. **For inbound calls, `false` does not mean that you may call the person.**
Check `zusammenfassung` and, if switched on, `transkript` for such a request before you call.

If someone asks not to be called again before we could confirm who they are, we do not know whether it was the right person. The
report then contains nothing about the conversation, whatever you switched on. `phoneNumber` is the number we called: please
block it. Such a report looks like this:

```json
{
  "anrufId": "3b9d7e14-6a52-4c08-8f3d-2e5a9c1b7f60",
  "aktenzeichen": "24-10815",
  "richtung": "ausgehend",
  "gespraechBeginn": "2027-01-18T14:05:00+01:00",
  "dauerSekunden": 21,
  "anrufergebnis": "selbst_beantwortet",
  "identitaetBestaetigt": false,
  "anruferName": null,
  "phoneNumber": "+493023125042",
  "callbackNumber": null,
  "callbackPreferredText": null,
  "zusammenfassung": null,
  "fallstatus": null,
  "vereinbarung": null,
  "bankverbindung": null,
  "kontaktsperre": true,
  "transkript": null,
  "audioUrl": null
}
```

## Example

All data is made up.

```json
{
  "anrufId": "8c5f0a52-3f0e-4a57-9a0b-6c1f2d7e9b10",
  "aktenzeichen": "24-10815",
  "richtung": "eingehend",
  "gespraechBeginn": "2027-01-15T10:30:00+01:00",
  "dauerSekunden": 184,
  "anrufergebnis": "selbst_beantwortet",
  "identitaetBestaetigt": true,
  "anruferName": "Erika Mustermann",
  "phoneNumber": "+493023125042",
  "callbackNumber": null,
  "callbackPreferredText": null,
  "zusammenfassung": "Erika Mustermann möchte die Forderung in Raten zahlen. Vereinbart sind sechs Raten zu 50 Euro per Lastschrift, die erste am 1. Februar 2027.",
  "fallstatus": "ratenplan",
  "vereinbarung": {
    "anzahlRaten": 6,
    "ratenhoehe": 50,
    "ersteFaelligkeit": "2027-02-01",
    "zahlungsart": "LASTSCHRIFT",
    "zugesagterBetrag": null,
    "zahlungBis": null
  },
  "bankverbindung": {
    "iban": "DE89370400440532013000",
    "kontoinhaber": "Erika Mustermann",
    "gespeichert": true,
    "neueIban": null
  },
  "kontaktsperre": false,
  "transkript": "Agent: Guten Tag, wie kann ich Ihnen helfen?\nAnrufer: Ich möchte in Raten zahlen, meine IBAN ist [IBAN].",
  "audioUrl": "https://recordings.example.com/8c5f0a52.mp3"
}
```

## Expected answers

We only look at the status code, not at the body of your answer.

| Your answer | What we do |
|---|---|
| any `2xx` | The report has arrived. We delete its content from our outbox. |
| `400`, `404`, `410`, `413`, `422` | The report is rejected. We do **not** send it again. |
| anything else, no answer within 15 seconds, no connection | We [try again](#retries). |

With OAuth, we request a new token after a `401` and repeat the request once right away.

## Retries

We try again after 1, 5, 15 and 60 minutes, then every hour. If a report has not arrived after 72 hours, we give up and delete
its content. Use `503` during maintenance: nothing is lost as long as your system is back within 72 hours.

## Duplicates and order

- **A report can arrive twice**, for example if your answer got lost. `anrufId` is unique per call: if you already have it,
  answer with `2xx` and do not create a second entry.
- Reports about the **same case** arrive in the order of the calls. A later report waits until the earlier one has arrived or
  been rejected. There is no fixed order between different cases.

## Test report

The test report has the same fields with made-up data, plus `"test": true`. Real reports never contain `test`. Its `anrufId`
starts with `test-` and its case number is `TEST-0001`, which does not exist in your system. Please answer with `2xx` anyway
and do not store it. Its `audioUrl` leads nowhere.

## Data protection

Reports contain personal data and, for a direct debit, bank details. Do not write the body to your logs.

If a call is moved to the trash in the dashboard before its report was sent, the report is deleted right away. The same applies if a
call or a case is deleted at TalkPilot. Restoring the call does not bring the report back. A report that is being sent at that very
moment can still arrive. Reports you have already received are yours to delete.

What we keep for the reports, and for how long:

- **The content of a report**, including the case number and any bank details, stays in our outbox until the report has arrived or
  been rejected. If neither has happened after 72 hours, we give up and delete the content within the next hour. This also applies
  to reports that are waiting while reports are switched off.
- **An entry without the content** stays for 90 days after that: the ID and time of the call, an internal reference to the case and
  whether the report arrived. The case number cannot be read from it.
- **If we look up cases in your own system** ([Case Data API](/guides/case-data-api#what-we-store)), we keep the case number the
  caller said for up to 25 hours after it expires, instead of up to one hour, while reports are switched on. It expires 15 minutes
  after its last use in the call. An instalment agreement that we sent to your system during the call is deleted together with the
  content of the report, or after 24 hours if no report is waiting.
