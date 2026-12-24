---
title: "Case Data API"
description: "The request a voice agent sends to your collection system, and the answer it expects"
---

A TalkPilot voice agent can look up a case in **your own collection system** during a call, instead
of in a list imported into TalkPilot. Your system answers one read-only request. This page describes
that request and the answer.

You enter the connection yourself, for each agent: see
[Set up the connection](#set-up-the-connection). If something is unclear before you start building,
write to [support@talkpilot.io](mailto:support@talkpilot.io).

## What you need

- An HTTPS address that returns **one case for one case number** as JSON.
- A login that can only read.
- A test case with invented data, so that the connection can be tested without a real person's data.

If you build the endpoint for TalkPilot, use the [default format](#default-format) below. If you
already have one, it can keep its own field names: you enter where each field is found. If your system
cannot answer such a request, you need a small adapter in front of it.

## Set up the connection

In the dashboard, open the agent and then **Identify caller**. An admin of your organization
(`client_admin`) can do this, and so can the TalkPilot team. Debt collection must be enabled for your
organization. Users with the role `client_employee` do not see the setup.

1. Under **Data source**, choose **The customer’s system** and enter the address, the login and, if they
   differ from the default format, the case number pattern and the fields.
2. Use **Test connection** with your test case.
3. Save. The change applies **from the next call**; there is no test step in between.
   A call that is running can notice the change: the agent may ask that caller for details once more.

**If you change the server, type the login again.** A login only counts for the server (scheme, host
and port) and the kind of login it was entered for. When one of them changes, the dashboard clears
what you typed, and a stored login is not used for the new server. Another path on the same server or
another header name keeps the login.

If somebody else saved the setup while your window was open, nothing is saved. Your input stays in
the window; close it and open it again to load the current setup.

### Test connection

The test sends one real request for the case number you enter, with the login you typed or the stored
one.

- It shows the result, the HTTP status, the duration and, for each field, whether it was found, is empty or cannot be read. It never shows a value of the case.
- Nothing from the answer is stored.
- **20 tests per hour and person, 40 per hour for the whole organization.**
- The rules for [address and network](#address-and-network) and the [limits](#limits) are the same as in a call. An address that leads to an internal network is reported like a system that cannot be reached.

## The request

```bash
curl "https://api.example.com/v1/cases/20451187?fields=case_number,last_name,first_name" \
  -H "Accept: application/json" \
  -H "X-Api-Key: YOUR_KEY"
```

It is always a `GET` without a body. You enter the address as a template:

```
https://api.example.com/v1/cases/{case_number}?fields={fields}
```

| Placeholder | Required | Replaced with |
|-------------|----------|---------------|
| `{case_number}` | yes, exactly once | The case number, URL-encoded. It can be in the path or in the query |
| `{fields}` | no, at most once | The fields needed for this request, separated by commas |

**Case number.** The caller says digits, and by default we send only those digits. If your numbers
have a fixed form, enter the pattern with one `#` per digit: with `IK-####-####`, the digits
`20451187` are sent as `IK-2045-1187`.

**Fields.** Use `{fields}` to return only what is asked for. The names are the ones your system uses,
with dots for nested fields, for example `debtor.name.last`. If you always return the whole case, we
use the fields needed for the request and drop the rest.

### Login

One of these, over HTTPS only:

| Kind | Header |
|------|--------|
| Key in a header | A header name of your choice, for example `X-Api-Key: YOUR_KEY` |
| Bearer token | `Authorization: Bearer YOUR_TOKEN` |
| User name and password (Basic) | `Authorization: Basic …` |

The login is stored encrypted. Do not put keys into the address. OAuth, client certificates and
requests that first fetch a token are not supported yet.

### Address and network

- `https` with a **valid certificate for the domain**. Self-signed or expired certificates do not work.
- **Only public addresses are reached**, in the test and in calls. If the host name resolves to an internal or otherwise non-public address, even as one of several, no request is sent.
- **Redirects are not followed.** Enter the final address.
- **We have no fixed outgoing IP address yet.** A system that only accepts listed addresses cannot be connected.
- Our requests come from the EU.

## Default format

Answer with status `200` and one JSON object in UTF-8:

```json
{
  "case_number": "20451187",
  "salutation": "Frau",
  "first_name": "Erika",
  "last_name": "Musterfrau",
  "company": null,
  "email": "erika.musterfrau@example.com",
  "street": "Musterstraße",
  "house_number": "12a",
  "postcode": "10115",
  "country": "DE",
  "creditor": "Beispiel Versand GmbH",
  "reason": "Order of 3 March 2026",
  "open_amount": 184.5,
  "amount_date": "2026-12-01",
  "due_since": "2026-04-15",
  "status": "open",
  "iban": "DE00123456780123456789",
  "payment_reference": "20451187"
}
```

If the case is not the whole answer, enter where it is, for example `data` or `items.0`.

| Field | Meaning | Accepted values |
|-------|---------|-----------------|
| `case_number` | Case number, **always required** | Text. Its digits must be exactly those of the number in the request, including leading zeros |
| `salutation` | Used when the agent addresses the person | `Herr`, `Frau`, `Mr`, `Ms`, `Mrs`, `m`, `f`, `w`. Anything else counts as none |
| `first_name`, `last_name` | Name of the person | Text |
| `company` | Company name, if there is one | Text |
| `email` | Email address | One address as text |
| `street`, `house_number` | Address | Text. If both are in one field, put them in `street` and leave `house_number` empty |
| `postcode` | Postcode, **needed for any case data to be given out** | Text with 5 digits, or 4 digits for `CH` and `AT` |
| `country` | Country of the address | Two letters: `DE`, `AT`, `CH`. Missing or in another form counts as Germany |
| `creditor` | Who the money is owed to | Text |
| `reason` | What the claim is about | Text |
| `open_amount` | Amount still open | Number, or text such as `1234.50`, `1.234,50` or `1,234.50`. In francs if `country` is `CH`, otherwise in euros |
| `amount_date` | Date the amount was calculated | `2026-12-31` or `31.12.2026` |
| `due_since` | Date the claim became due | `2026-12-31` or `31.12.2026` |
| `status` | Status of the case | Text, as the agent may say it |
| `iban` | Account the caller should pay to | Text, with or without spaces |
| `payment_reference` | Reference for the payment | Text |

- A field that is missing, `null` or empty counts as not stored.
- Return text or a number. An object, a list or `true`/`false` cannot be read. In a field that is used to check the caller, that is a technical error.
- An amount or a date in another format is left out, and the agent treats it as not stored.
- Texts are cut after 300 characters.
- In text, one point or comma followed by exactly three digits separates thousands: `"1.234"` is 1234.

## What your answer means

| Your answer | What the agent does |
|-------------|---------------------|
| `200` with the case | Goes on |
| `404`, or `200` with an empty body, `null`, `{}` or an empty list instead of the case | The case was not found. The agent reads the number back and asks again |
| Anything else: another status, a redirect, no valid JSON, another case, too large, too slow, no connection | Technical error. The agent says so and hands the call over, if a transfer is set up for the agent |

Use `404` only for a case that does not exist. For a problem in your system, answer with a `5xx`
status, so that the caller is not told that the number is wrong. If a case that was found earlier in
the call is suddenly not found, that is a technical error too.

## Limits

| Limit | Value |
|-------|-------|
| Time | 4 seconds in total, including a repeat |
| Repeat | At most one, after a connection error or a `5xx` status, if there is enough time left |
| Size of the answer | 256 KB |
| Requests per call | About five |

We ask again at each step of the call, so the agent always uses your current data. The caller is
waiting during each request: aim for well under one second.

## Which fields are asked for, and when

| Step | Fields |
|------|--------|
| Every request | `case_number` |
| Case number | None, or `last_name`, `first_name`, `company` and `email`, depending on the setup |
| Name, if it is checked | `last_name`, and `first_name` if the full name is checked |
| Address | `postcode`, `country`, and `street` and `house_number` if the full address is checked |
| Before case data are given out | The fields of the checks again, plus `salutation` and `last_name`, or `last_name`, `first_name`, `company` and `email` |
| After the caller is identified | The same fields and the case data switched on for the agent |

The first requests arrive **before we know who is calling**: a valid case number is enough for them.

## What we store

- **Your answers are not stored, cached or logged.** Each one is used for its request and then dropped.
- During the call we keep the case number the caller said, because we need it to ask again. It is valid for 15 minutes after its last use and deleted within an hour after that.
- With it we keep an encoded value of the details of the case that matched, to notice when they change during the call. The details cannot be read from it, and it is deleted together with the case number.
- After failed attempts to identify a caller, we keep an encoded value for the case for a limited time, to block further attempts. The case number cannot be read from it.
- After the caller is identified, the case data go to the language model of the agent, so that it can talk about the case.
- **What is said in the call is kept as in every call:** a name or an amount that is spoken is in the transcript and, if the call is recorded, in the recording.

## Checklist

- [ ] The address returns one case for one case number, with `GET` and over HTTPS
- [ ] The certificate is valid for the domain, and there is no redirect
- [ ] `case_number` is in every answer, as text
- [ ] An unknown number gives `404`, a problem in your system `5xx`
- [ ] The answer comes well within 4 seconds
- [ ] The login can only read, and there is a test case
