---
name: analyze-risks
description: "Build, update, or triage a Sekit client's risk register over the consultant MCP. Identify risks, set likelihood and impact (severity is computed from them), pick treatment and owner when decided, write a two-layer technical-plus-business description, link evidence, link the company's own controls as treatment, record who accepted an accepted risk and until when, and create or update each risk. Track each remediation action's status, owner, phase and target date with the per-action tools. Use whenever the user wants to add risks for a Sekit client, review or update a client's risk register, mark remediation progress, list or move remediation actions, approve a risk, record or renew a risk acceptance, or asks what the risks or open actions are for a client. Framework-agnostic. Read the sekit-mcp-guide skill first."
---

# Analyze risks

Drive a client's **risk register** through the Sekit consultant MCP. Read **sekit-mcp-guide**
first — connection, the `whoami → list_clients` orientation protocol, error/result shapes, and
the safety rules all apply here.

## When to use

The user wants to add risks to a client, review/refresh a register, record remediation progress
(on a risk or on one of its actions), see or move the client's remediation plan, or approve a
risk. You are the consultant's hands — you propose, they decide. Don't fabricate risks; ground
each one in evidence (the client wiki, control evaluations, declared facts).

## Process

### 1. Orient + resolve the client

`whoami` → `list_clients`; resolve the `client_organization_id` for the client the user named
(confirm if ambiguous).

### 2. Gather context (don't invent)

- **`list_risks(client_organization_id)`** — the existing register. Read it to refresh rather
  than re-create (and to avoid duplicating an `external_id` if you pass your own).
- **`list_risk_actions(client_organization_id)`** — the client-wide remediation plan: every
  action across the kept risks with its status, owner, phase and target date (step 6). Read it
  for "what is still open / who owns what / what is due" instead of walking `list_risks` risk
  by risk.
- **Knowledge base** — `wiki_search` / `wiki_read` for what's already known about this client
  (posture, prior findings, OSINT). See **manage-knowledge-base**.
- **Control posture** — `list_control_evaluations(client_organization_id)` and
  `list_gap_analyses(...)` for the gaps a risk rests on. A gap is the **condition** that lets a
  harmful event happen, not the risk itself: read the gaps, then ask what could go wrong because
  of them (step 3, *Risk statement, not a gap*).
- **`get_connections(client_organization_id, root)`** — for traceability questions ("what treats
  this risk, and what evidence backs that?"): the risk's direct stored links, such as its
  treatment controls and related framework controls; `expand` on a returned key follows the
  chain on to evaluations, evidence and governed documents (`document:<artifact_id>`). It is
  read-only and may be incomplete: check `complete`, and narrow with `types` when it is
  `false` (see the Connections row in sekit-mcp-guide).

Each risk you write should trace to something concrete — cite it.

### 3. Shape each risk

`create_risk` **required** fields (SK-345 — only the content the consultant knows on
detection day):

| Field | Notes |
|---|---|
| `client_organization_id` | from `list_clients` |
| `title` | the harmful event and what it hits, in one short clause (≤ ~15 words) — never a gap label |
| `description` | the risk statement: the event, the conditions that make it plausible (the gaps behind it, cited), and the impact on the asset or business |
| `likelihood` | integer **1–5** |
| `impact` | integer **1–5** |
| `impact_type` | `financial` \| `operational` \| `human_personal` \| `legal_regulatory` \| `reputational` \| `environmental_vital` |

**Never send `severity`** — it is COMPUTED server-side from likelihood × impact
under the client's own band thresholds (read them off the client resource:
`risk_band_critical` / `risk_band_high` / `risk_band_medium`; the product
default is 20/12/6) and returned on every read. Do not hardcode the bands:
two clients can band the same score differently.

Useful **optional** fields:

- `external_id` — OMIT it to have the server assign the next `R-NNN` for the client
  (numbers are never recycled; archived risks keep theirs). Pass one only when the client
  brings its own register ids (then it must be **unique per client** — check `list_risks`).
  Editable later via `update_risk`.
- `detected_date` — ISO-8601 (e.g. `"2026-06-09"`); defaults to today. Editable later.
- `treatment` (`mitigate` \| `accept` \| `transfer` \| `avoid`) — later TRIAGE: omit it
  until the consultant decides; `null` on `update_risk` sends a risk back to undecided.
- `owner_asset_id` — the risk's owner, as a REFERENCE to one of THIS client's assets of
  type `person` or `third_party` (find the id with `list_assets`). Never invent a person:
  if nobody in the inventory fits, leave it unset and say so. A `system` asset, an asset
  of another client, and an archived asset are all rejected. `null` on `update_risk`
  clears the owner. The free-text `owner_name` and the `owner_type` category it replaces
  are gone — sending either does nothing at all (this door strips unknown keys silently
  rather than erroring, so a stale habit fails invisibly).
- `status` (`open` default \| `in_progress` \| `closed`), `remediation_progress` (0–100),
  `target_date`, `review_date`, `detected_by`, `confidence`
  (`high`/`medium`/`low`, default `medium`).
- `residual_likelihood` / `residual_impact` — integers **1–5**, the TARGET post-treatment
  pair (the register's "inherent → residual" story). Set them ONLY when the consultant
  states or approves the estimate — never derive or invent the numbers yourself; when in
  doubt, leave them unset and ask. The residual score is computed server-side — don't
  send it. An explicit `null` clears an estimate. Reads carry `residual_warning`: true when
  the residual score is below the inherent one and no treatment control (step 5) is
  implemented. It is an alert, never a block: tell the consultant, don't change the numbers.
- `acceptance_rationale` — WHY a `treatment: "accept"` risk is accepted (owner, conditions,
  review horizon). Printed verbatim in the risk report's acceptance register, so write it
  for the client's management. Only meaningful with `treatment: "accept"`. The rest of the
  acceptance record (who accepted it and until when) is in step 4, *The acceptance record*.
- `recommended_actions` — the remediation plan as a list of CONTENT items
  `{action, effort, validates_when}` (plus the row `id` on update — see step 4). `effort`
  MUST be `low`/`medium`/`high` (SK-348 — the same shared vocabulary as `estimated_effort`;
  free text is rejected with a 422). Never send `effort_note`: it is reserved for
  pre-vocabulary text the migration parked, and when you update an item that carries one,
  preserve it verbatim unless you are setting `effort`, which resolves it. Every item is
  stored as its own tracked action row (SK-466): the row's `status`, `owner_asset_id`,
  `phase` and `target_date` are NOT writable here — this array is content-only and strict,
  so a tracking key inside an item is a 422 at every door. Track the work with the
  per-action tools in step 6. There is still no `timeline` field (retired in SK-348 fase
  B): an action's schedule is its `phase` + `target_date` on the tracked row, written with
  `update_risk_action`.
- `validates_when` (inside an action; «Criterio de cierre» in the console) is what must hold
  to call the action done: one sentence, a result someone else can check, never the action
  repeated. Good: "100% of accounts with customer access use a second factor". Bad: "Second
  factor enabled". Leave it out when there is no clear criterion.
- `related_controls` (control codes/refs), `applicable_regulations`,
  `compensating_controls`, `consequence`. There is no `primary_framework` field and no
  `nist_function` field: a risk's framework and its categorisation both travel on its
  linked controls (`control_links`), never as standalone attributes. A treatment link is not a `control_links` entry: catalog
  `control_links` name the requirements the risk relates to, while a treatment link names the
  company's own control that treats it (step 5).
- `report_visibility` — string list of audience tiers; the contract enum is
  `"executive"`, `"technical"`, `"audit"` (NOT `"client_facing"` — Sekit
  rejects an off-contract tier with a 422). On `create_risk`, omitting it gives `["technical"]`.

**Two-layer description (recommended).** Write `description` for the consultant (technical —
cite controls, evidence, specifics) and a plain-language business consequence the SME can read
in `consequence`. Don't say "PR.AA-01"; say "an attacker can send
emails that look like they came from your company." Don't repeat the same text in both layers.

#### Risk statement, not a gap

A gap finding and a risk say different things. The gap analysis records **what is missing**
("no evidence of offline backups"); the register records **what can go wrong because of it**.
Write every `title` and `description` as a risk statement with three parts:

1. **Event** — the harmful thing that happens, and who or what causes it (ransomware, a
   departed employee's live account, a supplier outage, a regulator's inspection).
2. **Condition** — why it is plausible here: the gaps, weaknesses or facts it rests on. This
   is where the gap belongs, as cause and evidence. Cite the control codes in
   `related_controls`, and back the risk with the evidence the gap rests on (step 7): the same
   client file or wiki page, or an `inference` evidence whose `body` cites the evaluation.
3. **Impact** — the asset or business process hit, and the consequence (data lost, service
   down, fine, contract lost). The SME-facing version goes in `consequence`.

Rewrite, never copy. A gap's title, a control evaluation's `summary`, or a control name is never
the `title`, and never the whole `description` or its opening. Gap wording may appear inside the
description only as the cited condition, after the event (as in the example below). A gap label
is a statement of absence that names no harmful event — "Lack of…", "Absence of…", "No
policy…", "Missing…", "Insufficient…", "Gap (high): no evidence of…". Neither field opens with
one or consists of one; lead with the event instead. If you cannot name the event a gap enables,
it is not yet a risk: leave it in the gap analysis and say so.

Gaps and risks are not one-to-one. Several gaps usually combine into one risk (flat network +
backups on the same network + no tested restore → one ransomware risk), and one gap can feed
several risks. Group them by the event, not by the control.

| Gap wording (stays in the gap analysis) | Risk statement (`create_risk` title) |
| --- | --- |
| No tenant network segmentation | Ransomware encrypts the legacy estate and its backups simultaneously |
| Lack of vulnerability management for the SaaS platform | Attackers compromise the SaaS platform through its known unremediated critical flaws |
| Access reviews without a cadence | A departed employee's still-active account is used to exfiltrate client records |
| Gap (high): no evidence of a supplier exit plan | A sole hosting supplier fails and the client cannot serve customers for weeks |

A full `description` for the first row: *"Ransomware reaching any workstation can spread across
the flat network to the legacy servers and the backup NAS on the same VLAN, encrypting
production and its only recovery copy at once (gaps: no network segmentation, backups not
isolated, restore never tested). The client would lose order and invoicing data and stay offline
until it is rebuilt."*

### 4. Create (or update)

- **New:** `create_risk(...)` with the fields above. Returns the created risk; note its `id`.
- **Existing:** `update_risk(client_organization_id, <id>, ...)` — PATCH semantics, pass only
  what changes (e.g. `remediation_progress`, `status`, `target_date`).
  If you resend `recommended_actions`, the array REPLACES the risk's action list. Carry each
  kept item's `id` (from `get_risk` / `list_risks`) so its row keeps its tracking state: with
  ids, an unchanged item keeps its row, an id-less item is a new row, a stored row you leave
  out is deleted, and the array order becomes the new order (an id from another risk, or the
  same id twice, is a 422). A wholly id-less array is matched by position instead — old-style
  saves keep working and surviving rows keep their tracking — so never reorder or remove
  items without ids. To change ONE action, prefer `update_risk_action` (step 6); it touches
  nothing else.

For a full register, **summarize the planned set and get a go-ahead** before firing many
`create_risk` calls (see Safety in sekit-mcp-guide).

#### The acceptance record (`treatment: "accept"` only)

An accepted risk records who accepted it, when, and until when. The record exists only when
the connector lists `list_risk_approver_options`. Without that tool the server predates it:
`acceptance_rationale` is the only acceptance field, and the approver and expiry keys below are
dropped silently (see *Unknown arguments are dropped silently* in sekit-mcp-guide). Then tell
the consultant the approver cannot be recorded yet, and never say an acceptance is approved.

When the tool is listed:

- **`list_risk_approver_options(client_organization_id)`** — who may approve: people with
  access to the client (`kind: "user"`, persons only, never agents) and its kept person assets
  (`kind: "asset"`). A person asset with a member's address is folded into that member
  (`matched_asset_ids` lists every folded asset; `matched_asset_id` is the first). The default
  approver is the risk owner when the owner is a kept person asset (or the member it matches,
  through any of their `matched_asset_ids`). Never invent an approver: if nobody fits, leave it
  unset and say so.
- **On `create_risk` / `update_risk`**, with `treatment: "accept"`, name ONE approver, never
  both:
  - `accepted_by_asset_id` — a person asset of THIS client. The acceptance is recorded today
    with a one-year expiry.
  - `accepted_by_user_id` — a person with access, from `list_risk_approver_options`. The
    acceptance stays PENDING until that person accepts it in the console.

  `acceptance_expires_at` (`YYYY-MM-DD`, after the accepted date; `null` = no expiry) and
  `acceptance_rationale` complete it. For a pending `accepted_by_user_id` approver, an omitted
  expiry means a year after they accept, and `null` means no expiry on purpose
  (`acceptance_no_expiry` reads true). The accepted date is never written here. Sending an
  acceptance field with any other treatment is a 422, and moving a risk off `accept` clears the
  whole record.
- **`record_risk_acceptance(client_organization_id, risk_id, ...)`** — record an acceptance on
  the approver's behalf, or renew an expired one. The treatment must already be `accept`. Name
  the approver with `accepted_by_asset_id` or `accepted_by_user_id`, or omit both to keep the
  one already named. `accepted_at` defaults to today in the client's timezone.
  `acceptance_expires_at` defaults to the expiry already chosen for a pending approver you keep
  (a date, or none when `acceptance_no_expiry` is true), and otherwise to a year after
  `accepted_at` (`null` = no expiry). **Only record an acceptance the approver actually
  gave**, and say who gave it and when before you write. You are the recorder. An agent's
  record applies and is listed for review in «Actualizaciones de agentes».
- **`accept_risk(client_organization_id, risk_id)`** — the named approver accepting it
  themselves («Aceptar riesgo»). It works only when the signed-in person is the
  `accepted_by_user_id` approver (`acceptance_awaits_viewer` is true); anyone else, and every
  agent, gets a 403. Call it only when that person tells you they accept. Never call it to
  record someone else's acceptance; use `record_risk_acceptance`.

Reads carry the record: `accepted_by_name`, `accepted_by_kind` (`asset` \| `user`),
`accepted_at`, `acceptance_expires_at`, `acceptance_no_expiry` (true when the expiry was
cleared on purpose, so a pending acceptance will have none once given; it is still
«Pendiente»), `acceptance_recorded_by_user_id` and `acceptance_recorded_by_name`,
`acceptance_expired`, `acceptance_awaits_viewer` (you are the approver it waits on), and
`acceptance_status`, judged against today in the client's timezone.
Describe an acceptance with the status's words and no stronger ones, because the client signs
on that basis and an expired or unanswered acceptance is exposure they still carry:

| `acceptance_status` | Meaning | Say (es) | Next step |
|---|---|---|---|
| `complete` | Approver named, accepted date set, not expired | «Aceptado · caduca <fecha>», or «Aceptado · sin caducidad» when `acceptance_expires_at` is `null` | None until the expiry |
| `pending` | Approver named, not accepted yet | «Pendiente» (awaiting `accepted_by_name`) | The approver accepts it, or record the acceptance they gave |
| `expired` | On or after `acceptance_expires_at` | «Caducada» | Renew with `record_risk_acceptance` or reconsider the treatment |
| `legacy` | Accepted with no approver on record | «Sin registrar» | Name an approver |
| `none` | Treatment is not `accept` | Nothing | None |

**Never call a pending or expired acceptance approved, current or in force.** An approved
risk (`approve_risk`, step 8) is not an accepted one. For a certification walk such as ISO
27001 clause 6.1, an accepted risk is done only when its `acceptance_status` is `complete`. A
mitigated risk is done when it names the company controls that treat it (step 5).

### 5. Link treatment controls (the company's own controls)

A risk is treated by the company's own controls (what the company does), linked one by one.
Find the control with `search_control_catalog(client_organization_id, q)` (its
`kind: "company_control"` hits, with `company_control_id`, `title`, `implementation_status`)
or `list_company_controls(client_organization_id)`. `get_company_control` shows the other
side: `treated_risks`, the kept risks a control already treats.

- **`link_risk_company_control(client_organization_id, risk_id, company_control_id)`** — the
  control must be a kept company control of the same company (another company's or an archived
  control is `not_found`). Idempotent: linking again returns the first link with
  `created: false`; it returns `{link, created}`. At most 50 per risk.
- **`unlink_risk_company_control(client_organization_id, risk_id, company_control_id)`** —
  removes the control from the risk's treatment; works for a link to an archived control.
  Idempotent: it returns `{removed}`, `false` when the control was not linked.

Whether a treatment is existing or planned is the control's own `implementation_status`
(`implemented` = existing; `in_progress` or `not_implemented` = planned), so never send
existing or planned: when the control becomes implemented, every risk it treats shows it.
`get_risk` / `list_risks` return the links as `treatment_controls`, each with its live
`implementation_status`.

Propose the links and get the consultant's go-ahead before writing them. A person's link
applies directly. An agent's link or unlink applies too and is listed for review in
«Actualizaciones de agentes» (see **Agent updates** in sekit-mcp-guide): «Marcar como
revisado» keeps it, «Descartar» undoes it.

### 6. Track remediation actions (per-action tools)

Every `recommended_actions` item is a tracked row. On `get_risk` / `list_risks` each item
carries its `id`, the content (`action`, `effort`, `validates_when`) and the tracking state:
`status` (`pending` default \| `in_progress` \| `done` \| `dismissed`), `owner_asset_id` +
`owner_asset_name`, `phase` (`short_term` \| `medium_term` \| `long_term`, or `null`) and
`target_date` (`YYYY-MM-DD`, or `null`). Tracking is written ONLY through these tools — never
through `update_risk`'s embedded array.

- **`list_risk_actions(client_organization_id, status?, phase?)`** — the client-wide action
  plan across all kept risks, ordered by the owning risk's score, then position. Each row is
  the action plus its owning risk (`risk_id`, `risk_external_id`, `risk_title`,
  `risk_severity`). Filters are exact matches; pass `phase: null` to list the actions with no
  phase yet. The console's **Acciones** view renders the same rows.
- **`create_risk_action(client_organization_id, risk_id, action, ...)`** — appends one action
  at the end of the risk's list. Only `action` is required; content (`effort`,
  `validates_when`) and tracking (`status`, `owner_asset_id`, `phase`, `target_date`) may be
  set at birth. Returns the created action with its `id`.
- **`update_risk_action(client_organization_id, risk_id, risk_action_id, ...)`** — PATCH
  semantics: an absent key is untouched, an explicit `null` clears a nullable field
  (`owner_asset_id`, `phase`, `target_date`, `effort`, `validates_when`). Content (`action`,
  `effort`, `validates_when`) is editable here too. Find `risk_action_id` on the risk's
  `recommended_actions` items or as the `id` of a `list_risk_actions` row. Returns the
  updated action.
- **`delete_risk_action(client_organization_id, risk_id, risk_action_id)`** — hard delete;
  the audit trail keeps the row image and the remaining actions keep their order. To park an
  action instead of removing it, set `status: "dismissed"` with `update_risk_action`.

`owner_asset_id` follows the same rule as the risk owner: a REFERENCE to one of THIS client's
assets of type `person` or `third_party`, resolved with `list_assets` — never a free-text
name. A `system` asset, another client's asset and an archived asset are rejected; `null`
clears the owner. Never invent an owner: if nobody in the inventory fits, leave it unset and
say so.

"Mark remediation progress" therefore has two levels: the risk (`update_risk` with `status`,
`remediation_progress`, `target_date`) and each action (`update_risk_action` with `status`,
`owner_asset_id`, `phase`, `target_date`). A risk whose actions are all `done` usually
deserves a status/progress update of its own — propose it, don't apply it silently.

### 7. Link evidence

For each risk, attach what backs it: `create_evidence(evidenceable_type="Risk",
evidenceable_id=<risk id>, kind=..., ...)`. See **manage-evidence-and-documents** for the
`kind → source` mapping.

### 8. Governance (when asked)

- `approve_risk` / `unapprove_risk` — any member of the team; only when the user explicitly approves.
  Approval signs off the risk's content. It does not record or complete an acceptance: a
  `pending` or `expired` acceptance stays one after approval (step 4, *The acceptance record*).
- `archive_risk` / `restore_risk` — soft-delete / undo. Any member, like the approvals.
- History: `list_risk_versions(client_organization_id, risk_id)` lists the risk's snapshots,
  newest first, with who wrote each (`actor_kind` `human`, `agent` or `service`; an
  `agent_run_id` opens in `get_agent_run`); `get_risk_version(..., snapshot_id)` shows one as
  it was. Read them before updating a risk an agent or a colleague changed. Reverting to an
  older version stays in the console.

## Constraints (the validator will reject otherwise)

- `likelihood` and `impact` are integers **1–5** (`residual_likelihood` /
  `residual_impact` too, when you send them).
- `impact_type` and `treatment` use the exact enums above. `severity` is not a write
  field — the server computes it, and neither is the owner's name: `owner_asset_id`
  carries a reference and the server resolves the name.
- A caller-passed `external_id` must be **unique per client** — a collision is a clean
  error; pick another (or omit it and let the server number the risk).
- `detected_date` is ISO-8601.
- Inside `recommended_actions` only `action`, `effort`, `validates_when`, `effort_note` (and
  `id` on update) are accepted — `status`, `owner_asset_id`, `phase` or `target_date` there
  is a 422. Never author `effort_note` yourself, but resend the one an item already carries:
  an omitted key clears the parked text on the stored row. On the per-action tools the
  vocabularies are exact: `status` `pending|in_progress|done|dismissed`, `phase`
  `short_term|medium_term|long_term`, `effort` `low|medium|high`, `target_date`
  `YYYY-MM-DD`; `owner_asset_id` is an asset reference, never a name.
- Ground every risk in evidence that exists; drop claims you can't cite.
