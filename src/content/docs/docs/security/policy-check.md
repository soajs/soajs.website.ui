---
title: Policy check
description: Ask your own policy service, in the OpenID AuthZEN format, before the gateway forwards a call to a marked API. Allow, refuse, or hold the call for a person to approve.
sidebar:
  order: 4
---

The policy check is in the Node.js gateway from 4.3.34 and the Go gateway from 4.4.37.

The ACL decides which APIs a key and a user may call. The policy check decides whether **this call**, with these arguments, may go ahead. Use it for actions that need a rule or a person: a refund above an amount, a delete, an order placed by an AI agent.

For the APIs you mark, the gateway sends a question to a service you run, the **check service**, before it forwards the call. The check service answers one of three ways:

- **allow**: the call goes on to the service;
- **refuse**: the caller gets `403` with your reason;
- **pending**: the call is held for a person to approve. The caller gets `428` with an approval id, and repeats the call with it later.

The question and the answer follow the [OpenID AuthZEN Authorization API 1.0](https://openid.net/specs/authorization-api-1_0.html) access evaluation, so the check service can be one you write or a policy engine that speaks AuthZEN.

The gateway keeps no state. Approval ids, approvals and expiry live in the check service.

## Where it runs

The check runs after the key, the ACL, OAuth and the user checks (`mt`), and before idempotency, rate limiting and the cache. A refused or held call is never counted, cached or replayed. See the [request chain](/docs/concepts/gateway/#middleware-pipeline).

## Turn it on

1. Set the shared secret in the gateway's environment, `SOAJS_GATEWAY_POLICY_SECRET`, or put it in a file and set `SOAJS_GATEWAY_POLICY_SECRET_FILE` to its path. The secret is never read from the registry. Without a secret, the check stays off and the gateway logs that once at error.
2. Add `policyCheck` to the `gateway` entry of the [custom registry](/docs/gateway/custom-registry/#policycheck):

```json
"policyCheck": {
  "enabled": true,
  "url": "https://checks.internal/access/v1/evaluation",
  "secretHeader": "x-check-secret",
  "timeoutMs": 800,
  "onError": "deny",
  "maxBodyBytes": 1048576,
  "subjects": ["agent"],
  "services": {
    "orders": {
      "apis": ["POST /orders", "DELETE /orders/:id"],
      "redact": {"POST /orders": ["body.card"]}
    },
    "reports": {"onError": "allow"}
  }
}
```

| Key | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | off | Turns the check on. |
| `url` | string | | The check service's evaluation endpoint. Required. |
| `secretHeader` | string | `x-check-secret` | The header that carries the secret. The check service must verify it. |
| `timeoutMs` | integer, ms | `800` | How long the gateway waits for an answer. |
| `onError` | string | `deny` | What happens when the check service cannot answer: `deny` or `allow`. See [Errors](#errors). |
| `maxBodyBytes` | integer | `1048576` | The largest body a marked call may have. |
| `subjects` | string[] | every caller | Ask only for calls by these kinds of caller: `agent`, `user`, `tenant`. See [Which callers are checked](#which-callers-are-checked). From 4.3.35 and Go 4.4.38. |
| `services.<service>.apis` | string[] | every API of the service | The APIs to check, as `"METHOD /route"` the way the service declares them, with `:param` segments. Without `apis`, every API of the service is checked, `GET` included. |
| `services.<service>.redact` | object | | Per API (`"METHOD /route"`), the argument fields replaced with `"[redacted]"` before they are sent. |
| `services.<service>.onError` | string | the global `onError` | Overrides `onError` for the service. |
| `services.<service>.subjects` | string[] | the global `subjects` | Replaces `subjects` for the service. An empty list means every caller. |

Services not listed are never checked.

### Which calls match

A call matches an entry of `apis` when the method is the same and the path has the same number of segments. A `:param` segment matches any one segment. Other segments compare decoded and ignoring case. A trailing slash and repeated slashes are ignored. This is looser than idempotency's match on purpose: a path the service would still route to a marked API, such as `/Orders/` for `/orders`, is checked too.

### Which callers are checked

By default, every call to a marked API is checked. `subjects` limits the check to some kinds of caller, the same types the question sends in `subject.type`:

- `agent`: a user whose token is [restricted](/docs/security/restricted-tokens/) to an agent;
- `user`: any other signed-in user;
- `tenant`: a call with no user signed in.

With `"subjects": ["agent"]`, agents are checked and people go straight through: their calls wait for nothing and their [call events](/docs/traffic/call-events/) have no `policy` field. Unknown types are ignored; a list with no known type counts as every caller, and the gateway logs that once at error. Over [MCP](#mcp-tools), the `_approvalId` argument appears only on tools whose API is checked for the calling agent.

## The question

The gateway sends a `POST` with a JSON body and the secret header:

```json
{
  "subject": {
    "type": "agent",
    "id": "6a0e000000000000000000ab",
    "properties": {
      "username": "orders-bot",
      "tenant": {"id": "6a0e00000000000000000001", "code": "ACME", "main": null}
    }
  },
  "action": {"name": "POST /orders", "properties": {"method": "POST"}},
  "resource": {
    "type": "api",
    "id": "orders/1/orders",
    "properties": {
      "service": "orders",
      "version": "1",
      "path": "/orders",
      "params": {},
      "query": {"dryRun": "false"},
      "body": {"sku": "A-100", "quantity": 40, "card": "[redacted]"}
    }
  },
  "context": {
    "requestId": "0f4c…",
    "env": "prod",
    "product": "SHOP",
    "package": "SHOP_AGENTS",
    "argsDigest": "sha256:e21a2d…",
    "mcpTool": "orders_post_orders",
    "approvalId": null,
    "idempotencyKey": "3f2b8c1e-9a4d-4e6f-8b2a-1c3d5e7f9a0b",
    "idempotencyTtlMs": 60000
  }
}
```

| Field | Holds |
|---|---|
| `subject` | Who is calling. `type` is `agent` when the user's token is [restricted](/docs/security/restricted-tokens/) to an agent, `user` for another signed-in user, and `tenant` when no one is signed in. A user carries their tenant, and its main tenant for a sub-tenant. |
| `action.name` | The method and the API route as declared, `POST /orders` or `DELETE /orders/:id`, never the raw path. |
| `resource.properties` | The service, its version, the path as received, the path parameters, the query and, for a JSON body, the body. Redacted fields read `"[redacted]"`. |
| `context.argsDigest` | `sha256:` and the hex SHA-256 of `METHOD`, the path, the query sorted by name, and the body bytes, joined by `\n`. It is computed before redaction, so it identifies the exact call even when fields are hidden. |
| `context.mcpTool` | The MCP tool name when the call came through [MCP](/docs/concepts/mcp/), else `null`. |
| `context.approvalId` | The approval id the caller repeated the call with, else `null`. |
| `context.idempotencyKey`, `context.idempotencyTtlMs` | The call's `Idempotency-Key` and how long the gateway keeps it, when [idempotency](/docs/traffic/idempotency/) will handle the call: turned on for that API, not a `GET`, a UUID v4 key. Else `null`. The check runs before idempotency, so a replayed call is asked again; with the key, the check service can recognise the same call, for example to count it once. Over MCP, `_idempotencyKey` is that header. The key is not part of `argsDigest`. From 4.3.37 and Go 4.4.40. |

To read the body before it asks, the gateway reads the whole body of a marked call, up to `maxBodyBytes`, and passes the same bytes on to the service.

## The answer

The check service answers `200` with JSON. Fields the gateway does not know are ignored.

| Answer | The caller gets |
|---|---|
| `{"decision": true}` | The service's answer. |
| `{"decision": false, "context": {"reason_user": "Orders above 25 items need a manager."}}` | `403`, code `184`, with `reason_user` as the message. `reason_admin`, if present, is logged and never shown to the caller. |
| `{"decision": false, "context": {"pending": {"approvalId": "ap-7f3", "retryAfter": 30}}}` | `428`, code `183`, a `Retry-After` header, and `approvalId` and `retryAfter` in the body. |

A held call answers:

```json
{
  "result": false,
  "errors": {"codes": [183], "details": [{"code": 183, "message": "Waiting for approval."}]},
  "approvalId": "ap-7f3",
  "retryAfter": 30
}
```

### Approvals

The caller repeats the same call with the header `approval-id: ap-7f3`. The gateway asks again, with the id in `context.approvalId`, and the check service decides: allow it once approved, keep it pending, or refuse it.

Make approval ids single use, give them an expiry, and accept one only for the call it was issued for: compare `argsDigest` with the one in the first question. The gateway passes the id on and checks nothing else about it, apart from its form: printable characters, at most 256.

## MCP tools

A tool whose API is marked gets an optional `_approvalId` argument. When the call is held, the tool result tells the agent to wait and retry with `_approvalId`, and carries `approvalId` and `retryAfter` in `structuredContent`. The gateway sends `_approvalId` as the `approval-id` header; it is never sent to the service as an argument. A refused call returns the reason as a tool error.

## Errors

| Case | Answer |
|---|---|
| The check service times out, cannot be reached, answers a status other than `200`, or answers something that is not one of the forms above | Per `onError`: `deny` answers `503`, code `185`; `allow` lets the call go on. Both log the cause at error. |
| The body is larger than `maxBodyBytes` | `413`, code `186`. |
| The body cannot be read | `400`, code `186`. |

Choose `allow` only for APIs where letting a call through is safer than refusing it while the check service is down.

## Call events

With [call events](/docs/traffic/call-events/) on, the record of a checked call holds `policy`: `allow`, `deny`, `pending` or `error`, and `approvalId` when there is one. This gives a trail of which calls were held and approved.

## Writing a check service

The check service is yours: a small HTTP service, a policy engine, or an approval queue with a page where an admin approves. It should:

1. verify the secret header and refuse anything else;
2. decide from `subject`, `action` and `resource`;
3. for a pending call, store the approval id with the `argsDigest`, the subject and an expiry, and answer `pending`;
4. when the call comes back with the id, check that it matches and is approved, mark it used, and answer `true`.

Keep it fast. Every marked call waits for it, up to `timeoutMs`.
