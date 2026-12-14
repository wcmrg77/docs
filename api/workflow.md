---
title: "Workflow"
description: "Read, replace and undo the multi-state conversation flow of an agent"
---

Multi-state agents keep their conversation logic in a **workflow** — a set of states the
agent moves through during a call. The agent's `prompt` only holds the global part
(identity, tone, general rules); the actual call flow lives here.

Single-prompt agents have no workflow. For them this endpoint returns `null`.

<Note>
  The workflow is **not** part of `PATCH /v1/agents/{agent_id}`. It is a large object and
  is validated before it is stored, so it has its own endpoint.
</Note>

## Data model

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Workflow name (1–100 chars) |
| `description` | string | Optional summary (max 500 chars) |
| `steps` | array | 1–20 states, see below |

### Step

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Unique within the workflow (1–50 chars) |
| `name` | string | yes | Display name (1–100 chars) |
| `description` | string | yes | The instructions for this state (1–20000 chars) |
| `completion` | string | yes | When this state is considered done (1–2000 chars) |
| `step_type` | string | no | `prompt` (default) or `action` |
| `tools` | array or `null` | no | Tools the agent may use in this state (max 20), see below |
| `next` | array or `null` | no | Allowed follow-up states, `[{ "id": "..." }]` (max 10), see below |

Every `next[].id` must reference an existing step `id`.

Missing and empty mean different things:

| Value | `tools` | `next` |
|-------|---------|--------|
| missing or `null` | all tools of the agent | the next state in the list, or any other state the agent picks |
| list | only these tools, all others are blocked in this state | only these states |
| `[]` | no tools | the workflow ends here |

`advance_workflow` and `end_call` work in every state, and `extract_x` includes `set_x`.
Tool names are stored the way the runtime uses them: umlauts are transliterated and other
characters outside `a-z A-Z 0-9 _ . -` are removed.

## Endpoints

### Get workflow

```
GET /v1/agents/{agent_id}/workflow
```

**Permission:** `agents:read`

```bash
curl -H "X-API-Key: $TP_KEY" "$TP_BASE/agents/$AGENT_ID/workflow"
```

Response:

```json
{
  "agent_id": "agent-uuid",
  "workflow": {
    "name": "Inbound Call Flow",
    "description": "intent_analysis routes, callback_info is terminal.",
    "steps": [
      {
        "id": "intent_analysis",
        "name": "Anruf-Analyse",
        "description": "Erkenne das Anliegen und route weiter.",
        "completion": "Anliegen erkannt und weitergeleitet.",
        "step_type": "prompt",
        "next": [{ "id": "callback_info" }]
      },
      {
        "id": "callback_info",
        "name": "Rückruf-Daten aufnehmen",
        "description": "Nimm die fehlenden Pflichtangaben auf.",
        "completion": "Daten erfasst, Anruf beendet.",
        "step_type": "prompt",
        "next": []
      }
    ]
  },
  "updated_at": "2025-07-26T14:41:23Z",
  "revision": "9f2c41d07ab35e68"
}
```

`revision` is a fingerprint of the content. Without a workflow it is `null`.

### Replace workflow

Replaces the workflow completely. There is no partial update — send the full object.

```
PUT /v1/agents/{agent_id}/workflow
```

**Permission:** `agents:write`

```bash
curl -X PUT -H "X-API-Key: $TP_KEY" -H "Content-Type: application/json" \
  -d @workflow.json \
  "$TP_BASE/agents/$AGENT_ID/workflow"
```

The body may be the workflow object itself or wrapped as `{"workflow": { ... }}`.

The response has the same fields as `GET`, plus `hinweise` (see [Validation](#validation)).

To make sure you do not overwrite a change made in the meantime, send the `revision` you read:

```json
{
  "workflow": { "name": "Inbound Call Flow", "steps": [ ... ] },
  "expected_revision": "9f2c41d07ab35e68"
}
```

If the stored workflow is different by now, the response is `409 WORKFLOW_CHANGED` and nothing
is written. Without `expected_revision` the workflow is saved without this check.

To remove the workflow and turn the agent back into a single-prompt agent, send `null`:

```bash
curl -X PUT -H "X-API-Key: $TP_KEY" -H "Content-Type: application/json" \
  -d '{"workflow": null}' \
  "$TP_BASE/agents/$AGENT_ID/workflow"
```

### Undo the last change

Restores the version from before the last change, no matter where it was made (API, dashboard).
If the agent had no workflow before, it has none afterwards. A second call brings the change
back. The last 20 versions per agent are kept.

```
POST /v1/agents/{agent_id}/workflow/undo
```

**Permission:** `agents:write`

```bash
curl -X POST -H "X-API-Key: $TP_KEY" "$TP_BASE/agents/$AGENT_ID/workflow/undo"
```

The body is optional and may contain `expected_revision`. Without an earlier version, or if
restoring it would change nothing, the response is `409 NO_WORKFLOW_VERSION`.

### Validation

The workflow is validated against the same rules the voice runtime enforces. If it is
invalid, nothing is written and the response is `400 VALIDATION_ERROR` listing every
problem found:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid workflow definition",
    "details": [
      { "field": "steps[0].completion", "message": "Required, must be a non-empty string" },
      { "field": "steps[1].next[0].id", "message": "References unknown step 'callbak_info'" }
    ]
  }
}
```

<Warning>
  This validation matters: the runtime silently discards a workflow it cannot parse and
  the agent then runs **without** its states. Rejecting the write is the safer failure.
</Warning>

After that, the flow itself is checked. These problems also have a `code`, the affected `step_id`
and, if a tool is affected, `tool`. The `message` is German text for the user.

| Code | Meaning |
|------|---------|
| `nicht_erreichbar` | No path leads from the first state to this one |
| `werkzeug_unbekannt` | A name in `tools` is not a tool of this agent |
| `weiterleitung_verweist` | A transfer tool switches to a missing state when the transfer fails (`config.on_failure_workflow_step`) |
| `werkzeug_ausgeschaltet` | The tool is disabled for this agent (never blocks) |

Only problems the stored workflow did not already have lead to `400`. All others are returned in
`hinweise` and the workflow is saved, so an old problem never blocks a change of wording:

```json
{
  "hinweise": [
    {
      "field": "steps[1].tools[0]",
      "message": "Das Werkzeug „transfer_to_team“ im Schritt „Beratung“ ist am Agenten ausgeschaltet.",
      "code": "werkzeug_ausgeschaltet",
      "step_id": "beratung",
      "tool": "transfer_to_team"
    }
  ]
}
```

### Protected states

Some states carry further fields that secure the flow, for example `gate_requires`: the agent may
only leave the state once the caller is identified. With a login (dashboard) these fields are kept
automatically if they are missing in the request. Changing or adding one, or removing a protected
state, is rejected with `403 WORKFLOW_PROTECTED`, also when undoing a change. If the stored
workflow has protected states, its first state must also stay the first one, because every call
starts there.

API keys may set these fields. Send them along when you replace a workflow: a field you leave out
is removed.

## Related resources

- [Agents](/api/agents) — agent configuration and prompt
- [Tools](/api/tools) — tools that steps can reference
