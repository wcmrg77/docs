---
title: "Schedule & Secondary Agent"
description: "Hand calls outside business hours and on public holidays to a second agent"
---

A phone number is answered by its **main agent**. For the time outside your business hours (nights, the lunch break, weekends and public holidays) you can set a **secondary agent** that takes over. In the dashboard this agent is called the **agent outside business hours**; older texts and the API call it the backup agent.

## How it works

- The **main agent** is the agent for your business hours. It is the agent connected to the phone number.
- The **secondary agent** is the agent for the time outside business hours.
- The schedule rules on the main agent are the **hours of the secondary agent**, i.e. the times outside your business hours. During these hours, and all day on the public holidays of the selected federal state, the secondary agent takes the call.
- If no secondary agent is set, the main agent always takes the call.
- During the secondary agent's hours, the main agent does not transfer calls to your staff.
- All times are in `Europe/Berlin`.

## Setting it up

1. Open the detail page of the main agent (the one connected to the phone number).
2. In the group **Erreichbarkeit** (Reachability), open **Außerhalb der Geschäftszeiten** (Outside business hours).
3. Choose the **agent outside business hours** and switch it to **Aktiv** (Active).
4. Under **Zeiten außerhalb der Geschäftszeiten** (Hours outside business hours), add one rule per block of time:
   - **Days**: the weekdays the rule applies to
   - **From** and **To**: the start and end of the block
5. Choose the **federal state** for public holidays.
6. Save the agent.

### Example

Business hours Monday to Friday 08:30–12:30 and 13:30–17:00, closed at the weekend. The rules list everything outside these hours:

| Rule | Days | From | To |
|------|------|------|----|
| 1 | Mon - Fri | 00:00 | 08:30 |
| 2 | Mon - Fri | 12:30 | 13:30 |
| 3 | Mon - Fri | 17:00 | 23:59 |
| 4 | Sat - Sun | 00:00 | 23:59 |

The time field cannot hold 24:00, so a block that runs to the end of the day ends at **23:59**. "23:59" counts as midnight.

## Public holidays

Choose the federal state whose public holidays apply, or **Bundesweit** (nationwide) for nationwide holidays only. On these days the secondary agent takes the call all day.

## Setting the schedule via the API

Set the secondary agent with `backup_agent_id` and the rules with `schedule` (see the [Agents API](/api/agents)):

```json
{
  "backup_agent_id": "<id of the secondary agent>",
  "bundesland": "NW",
  "schedule": {
    "rules": [
      { "days": [1,2,3,4,5], "start_time": "00:00", "end_time": "08:30" },
      { "days": [1,2,3,4,5], "start_time": "12:30", "end_time": "13:30" },
      { "days": [1,2,3,4,5], "start_time": "17:00", "end_time": "23:59" },
      { "days": [0,6], "start_time": "00:00", "end_time": "23:59" }
    ]
  }
}
```

Days: `0` = Sunday, `1` = Monday, ..., `6` = Saturday; `7` is also read as Sunday. The rules are always evaluated in `Europe/Berlin`, whatever time zone is stored with the schedule.

## Pausing an agent

There is no separate vacation mode any more. To pause an agent, switch it off in the agent list (or set `is_active: false` via the [Agents API](/api/agents)); calls then go to the backup agent, if one is configured. For planned absences of your staff, use the employee status (`urlaub`, `krank`, …) — see [Employee Management](/product/employee-management).
