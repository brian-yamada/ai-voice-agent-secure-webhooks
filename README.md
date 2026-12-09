# AI Voice Agent: Secure Webhook Integration (Retell AI + n8n)

Connecting an AI voice receptionist to self-hosted workflow automation, with authenticated event delivery and no exposed inbound ports.

> **Scope:** Hands-on engineering test case in a self-hosted lab. Not a production or customer deployment.

## The business problem

Small businesses miss calls, and every missed call can be a lost booking. An AI voice receptionist can answer, but it only creates value if call events reach the business's systems reliably and securely. An unauthenticated webhook lets anyone trigger the business's workflows or write into its data.

## What I built

| Area | What I did |
|---|---|
| Voice agent | Configured a Retell AI receptionist for a demo salon, with guardrails: truthful AI disclosure, no invented prices, hours or policies, and confirmation before acting |
| Event delivery | Sent call-started, call-ended and call-analyzed events to a webhook endpoint |
| Workflow orchestration | Built the n8n workflow: webhook, signature verification, response nodes and a rules-based event router |
| Infrastructure | Ran n8n in Docker on a dedicated container network with no published ports |
| Secure ingress | Published through Cloudflare Tunnel (outbound-only, no open inbound ports) |
| Request authentication | HMAC-SHA256 signature verification on every incoming webhook, with a 5-minute timestamp window |
| Validation | Functional tests (delivery, routing) and security tests (missing, invalid and expired signatures) |

## Architecture

```
Retell AI ──HTTPS──> Cloudflare edge ──Tunnel──> n8n webhook
                                                     │
                                        HMAC-SHA256 signature check
                                          │                      │
                                   valid (HTTP 200)      invalid (HTTP 401)
                                          │
                                   Event router (rules)
                            ┌─────────────┼─────────────┐
                      Call started   Call ended   Call analyzed
```

**Access control is layered by path:**

| Path | Control |
|---|---|
| n8n admin portal | Cloudflare Access: named-admin allow policy |
| `/webhook/*` (production webhooks) | Access bypass for this path only. Authentication is enforced in n8n with HMAC. |
| API and test-webhook paths | Cloudflare Access service tokens only |

HMAC authenticates the *message* at the application layer. Cloudflare handles *transport*: TLS in transit and no open inbound ports.

## Security controls

- **Authentication:** only requests signed with the shared Retell secret are processed.
- **Integrity:** any change to the payload invalidates the signature.
- **Replay limiting:** timestamps older than five minutes are rejected.
- **Fail closed:** a missing or invalid signature, or an expired timestamp, returns HTTP 401 before routing.
- **Deterministic routing:** events branch by type through fixed rules; no untrusted data drives execution paths.

## Validation results

| Test | Expected | Result |
|---|---|---|
| Event delivery through the tunnel | Delivered to n8n | Pass |
| Valid signature | HTTP 200, routed by event type | Pass |
| Missing signature | HTTP 401 | Pass |
| Invalid signature | HTTP 401 | Pass |
| Expired timestamp | HTTP 401 | Pass |

**Platform estimates from testing (not production metrics):** about $0.13 per minute of talk time, with 0.8–1.3 s response latency.

## Not claimed

Production deployment, customer usage, performance at scale, or business outcomes.

## What this led to

Securing a single agent's integration showed a larger gap: small businesses have no visibility into what their AI agents can access or do. That became the focus of my next project, AI agent discovery and governance monitoring.

## Stack

Retell AI · n8n · Docker · Cloudflare Tunnel · Cloudflare Access · HMAC-SHA256
