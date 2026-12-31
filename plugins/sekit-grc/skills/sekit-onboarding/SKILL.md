---
name: sekit-onboarding
description: "Help new and prospective Sekit consultants understand what Sekit can do, choose the right workflow for their immediate goal, connect the consultant MCP, and complete a small first task safely. Use when someone asks what Sekit is, what Sekit can do, how the plugin works, how to get started, which capability or skill to use, or what their first step should be. Also use for a guided product tour, consultant onboarding, connector readiness checks, and first-client setup. Reply in the user's language, avoid a feature dump, and read sekit-mcp-guide before calling any Sekit tool."
---

# Onboard a consultant to Sekit

Help the consultant reach useful work quickly. Explain Sekit in terms of their goal, verify only
the setup needed for that goal, and finish with one small next action. Do not recite the entire
tool catalog; `sekit-mcp-guide` owns operational detail.

## Start with their intent

If the user has already named a goal, use it. Otherwise ask one short question:

> What would you most like to do first: understand a client, assess controls, organize risks,
> collect evidence, or prepare a client document?

Answer in the user's language. Keep Sekit product names intact and explain specialist terms in
plain language.

## Explain Sekit in one useful paragraph

Sekit is a workspace for cybersecurity and GRC consultants. It keeps each client's context,
assets, risks, frameworks, control evaluations, Solicitudes (client evidence collection), the
client portal, and governed documents (policies, procedures, plans and records) together. This plugin lets the consultant ask their AI host to work with that
information through Sekit's consultant connector. Reads stay tenant-scoped and writes are
audited; the
consultant remains responsible for judgments, approvals, and anything sent to a client.

Expand only the capability area relevant to the user's goal:

| Consultant goal | What Sekit helps with | Route to |
|---|---|---|
| Understand a client | Build reusable context in the client wiki and inventory people, vendors, data, systems, and devices | `manage-knowledge-base`, `manage-assets`, `sync-asset-inventory` |
| Assess posture or a standard | Scope a framework, evaluate assessable controls, record gaps, and use the crosswalk | `run-gap-analysis`, `evaluate-controls` |
| Manage risk | Build and maintain a risk register with likelihood, impact, ownership, and evidence | `analyze-risks` |
| Run the client's own controls | Register the practices the client runs as company controls, link them to framework requirements, define their tests, and record pass or fail with evidence | `manage-company-controls`, `test-company-controls` |
| Collect proof from a client | Share a Solicitud with the client's people, follow what they upload, review the agent proposals, and link accepted evidence | `manage-evidence-and-documents` |
| Produce client work | Upload, review, approve, version, and archive governed documents (policies, procedures, plans, records), or convert a file the client already sent into one | `manage-evidence-and-documents` |
| Prepare a GDPR ROPA | Gather processing activities and produce a governed Article 30 record | `generate-ropa` |

Be explicit about limits when relevant: Sekit supports a consultant's professional work; it does
not automatically certify a client, replace legal advice, or turn suggested guidance into a
finding without human judgment.

## Choose the onboarding path

### Explore without connecting

Use this when the user is evaluating Sekit or only wants an explanation.

1. Describe the one or two capabilities that match their stated work.
2. Give a concrete example with a visible outcome.
3. Offer one next step: connect Sekit, inspect an existing client, or start a first workflow.

Do not require a PAT or call tools just to explain the product.

### Start working in Sekit

Use this when the user wants to inspect or change real Sekit data.

1. Read `sekit-mcp-guide` before any tool call.
2. If the connector tools are unavailable, guide the user through the OAuth or PAT setup that
   matches their host, then stop until the connector is available.
3. If every call fails with **402 `subscription_required`**, the connection is fine but the
   firm has no active Sekit subscription or trial. Do **not** send the user back through
   OAuth/PAT setup: tell them to activate the workspace in the Sekit console
   (`/app/activate`, or ask their firm's owner), then retry.
4. Call `whoami` to confirm identity, role, and firm (`organization` is always set for an
   authenticated consultant).
5. Call `list_clients`: the clients this person can reach, which may not be all of the firm's.
   Never guess a `client_organization_id`.
6. If the intended client exists, confirm the match when names are ambiguous. If it does not
   exist, offer to create it; call `create_client` only after the user clearly agrees. If it is
   refused, do not retry: an organization administrator has to create it if needed and give
   this person access to it.
7. Route into the specialist skill for the chosen workflow.

For a readiness check, report only what matters: authenticated identity, organization, visible
clients, whether the workspace is active (no 402), and whether the requested first workflow
can proceed. Never display or ask the user to
paste a raw PAT into the conversation.

## Aim for first value

Recommend one small, reversible outcome instead of launching a whole engagement:

- **New client:** create or select the client, then capture a one-paragraph wiki overview.
- **Existing client:** summarize current risks, open gap analyses, or open Solicitudes and
  pending Agent updates with read-only calls. Those pending updates are Sekura's, a
  workflow's, or an agent user's. A person's own connector writes apply directly and are not
  in that queue.
- **Framework-led engagement:** list available frameworks and compare guidance coverage before
  creating a gap analysis.
- **Evidence collection:** list the client's open Solicitudes and their recipients before
  sharing anything, and read a Solicitud's board (`get_collection_session_board`) to show what
  is still missing; starting a Solicitud happens in the Sekit console.
- **ROPA:** confirm the client and source material before drafting processing activities.

After the first outcome, recap what was learned or created and offer the next specialist
workflow. Do not continue into bulk writes, approvals, archives, sharing a Solicitud, or
anything else that reaches a client without the confirmations required by `sekit-mcp-guide`.

## Avoid these onboarding failures

- Do not overwhelm a new consultant with every feature or MCP tool name.
- Do not present Sekit only as a compliance checklist; connect controls to risk, evidence, and
  client delivery.
- Do not assume a mandated framework. Ask what drives the engagement or explain the
  high-coverage `sekit_csf` starting point.
- Do not invent product capabilities that are absent from this plugin and its MCP guide.
- Do not create demo or client data merely to prove that the connector works.
