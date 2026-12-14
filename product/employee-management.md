---
title: "Employee Management"
description: "Manage employee records, status, and availability"
---

Employees are the human staff members your AI agents can route calls to. Manage their availability, contact information, and notification preferences on the **Mitarbeiter** page.

## Employee statuses

Each employee has a status indicating their availability:

| Status | Color | Meaning |
|--------|-------|---------|
| **Anwesend** (Present) | Green | Available for calls |
| **Urlaub** (Vacation) | Orange | Away on vacation |
| **Krank** (Sick) | Red | On sick leave |
| **Weiterbildung** (Training) | Blue | In training |
| **Notdienst** (Emergency) | Purple | On-call for emergencies |

Change an employee's status by clicking the status badge on their card and selecting the new status from the dropdown.

## Employee cards

Each employee is displayed as a card showing:

- **Name** — Click to edit inline
- **Phone number** — Contact number for call transfers
- **Email** — Click to edit inline
- **Status badge** — Click to change status
- **Active toggle** — Client-Admins and above (not Client-Employees, not read-only roles) switch an employee on or off. Active means the employee can be assigned work and receives email notifications; it does **not** make them reachable by phone (see [Call forwarding on request](#call-forwarding-on-request)). Inactive cards are dimmed and locked except for this toggle, so inactive employees can be switched back on here. The shared inbox (Sammelpostfach) has no toggle.
- **Email notifications** — Toggle whether the employee receives call-related emails (`get_mail`)
- **Forwarding badge** — "Weiterleitung beantragt" (requested) or "Weiterleitung eingerichtet" (set up), visible to everyone who sees the card

## Adding employees

1. Go to **Mitarbeiter** in the sidebar
2. Click **Mitarbeiter hinzufuegen** (Add Employee)
3. Fill in the details:
   - **Name** (required)
   - **Phone number** (optional; required when forwarding is requested)
   - **Anrufe an diese Person weiterleiten** (Forward calls to this person) — off by default, see below
   - **Select agents** (required) — Which agents this employee is linked to
   - **Responsibilities** and **Start date** (required)
   - **Email**, substitute and forwarding reasons (optional, under "Weitere Details")
4. Click **Mitarbeiter hinzufuegen** (Add Employee)

New employees are **active immediately**: they can be assigned work and receive email notifications right away. Nobody at TalkPilot has to activate them anymore.

An employee can only be linked to agents and agent phone numbers of their own organization. If an agent or phone number belongs to another organization, saving is rejected with a message explaining why.

## Forwarding rules

When creating or editing an employee, you can set up forwarding rules:

| Field | Description |
|-------|-------------|
| **Start date** | When the forwarding takes effect |
| **Substitute** | Who handles this employee's calls while away |
| **Responsibilities** | What this employee is responsible for |
| **Reasons** | Why calls should be forwarded (e.g., vacation, training) |

When a forwarding rule is created, a webhook notification is sent (if configured in profile settings).

## Call forwarding on request

Whether the AI agent can put a caller through to an employee is set up by TalkPilot by hand (a forwarding slot or a transfer tool on the agent). Customers request it per person:

- **When adding** an employee, tick **Anrufe an diese Person weiterleiten**. The phone number then becomes required. The hint "TalkPilot richtet die Weiterleitung ein und meldet sich." explains what happens next.
- **Later**, Client-Admins and above click **Weiterleitung beantragen** on an employee card. The action only appears when the employee is active, a phone number is stored and no request exists yet.

Each request sends one support ticket to TalkPilot (naming the employee, phone number, all selected agents, the organization and the responsibilities) and shows the badge "Weiterleitung beantragt" on the card. If the ticket cannot be sent, the request is withdrawn and a message asks to try again; the employee itself stays created.

After setting up the forwarding, TalkPilot opens the agent detail page, where the employee card shows "Weiterleitung beantragt am …" with the button **Als eingerichtet markieren**. The card on the Mitarbeiter page then shows "Weiterleitung eingerichtet". This badge is a display, not a technical check: it is only correct if it is marked after the setup.

Only Super-Admins and Dev-Admins can mark a forwarding as set up; the database rejects the change for everyone else (`employees.forwarding_enabled_at`, trigger `trg_employees_zz_weiterleitung_guard`). The shared inbox (Sammelpostfach) needs no forwarding.

## Statistics

At the top of the Mitarbeiter page, you'll see:

- **Total employees** — Count across all linked agents
- **Present** — Number currently available
- **Absent** — Number currently unavailable

## Via API

Manage employees programmatically — see [Employees API](/api/employees). Common use case: sync employee status from your HR system.
