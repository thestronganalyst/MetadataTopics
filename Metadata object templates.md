# Metadata object templates

Nov 26, 2026

## How the pack works

Every object is one markdown file: the YAML frontmatter is the machine record and the body is the human explanation. All names in the examples are made up.

- **One file per object.** The filename is the object's `id`, so `table.main.sales.orders.md` holds the table `main.sales.orders`.
- **Two identifiers.** `id` is readable and used in links. `uid` is Unity Catalog's own object ID where one exists and a generated ID elsewhere. It never changes, so feedback and Confluence pages survive a rename.
- **Three kinds of field, kept apart.** Authored fields are edited by people through pull requests. The `synced` block is written by the sync job from the source system. Fast-changing numbers such as usage and row counts go in generated sidecar files.
- **Object files change only when the record changes.** That keeps the git history readable as a history of decisions.
- **Nesting is declared once, on the child.** `parent` names the container. Lists of children are generated, never kept by hand.
- **Links are quoted wikilinks.** `"[[table.main.sales.orders]]"` draws the graph in Obsidian and strips down to an `id` for machines.
- **Every object has exactly one owner, and the owner is a person.** Groups can be stewards, never owners.
- **Feedback lives beside the record, not in it.** Votes and comments are rows in a Databricks table. Only an accepted suggestion changes the file.

## Object model and nesting

Two relationships cover every case: an object lives inside at most one parent, and it points to any number of other objects.

&#91;embedded content: object model · the main types and the 2 relationships\]

A box inside a box is a `parent` link, and an arrow is a reference. Domains, terms, processes, systems and groups can also nest inside their own type. Volumes, functions and models sit in a schema beside tables, and apps and agents sit in a system beside jobs.

| Type | Lives inside (`parent`) | Points to | Parts kept inline |
| --- | --- | --- | --- |
| catalog | nothing | domain |  |
| schema | catalog | domain |  |
| table or view | schema | terms, source system, producing job, upstream tables | columns |
| volume | schema | source system, jobs that consume it |  |
| function | schema | terms | parameters |
| model | schema | training tables, feature columns |  |
| domain | a broader domain, or nothing |  |  |
| term | a broader term, or nothing | domain, tables and columns that implement it |  |
| metric | nothing | domain, terms, source tables |  |
| process | a broader process, or nothing | domain, systems, jobs that carry it out | steps |
| data product | nothing | domain, member tables, metrics, dashboards, reports |  |
| policy | nothing | tags or objects it applies to, functions that enforce it |  |
| tag | nothing | groups that may assign it | values |
| report | the system that hosts it | source tables, metrics, audience groups |  |
| dashboard | the system that hosts it | source tables, metrics, audience groups | panels |
| job | the system that runs it | tables it reads and writes | tasks |
| app | the system that hosts it | objects it reads and writes, functions and agents it calls |  |
| agent | the system that runs it | tools, objects it reads and writes, escalation group |  |
| system | a larger system, or nothing |  |  |
| person | nothing | manager |  |
| group | a larger group, or nothing |  |  |

Inline parts have no file of their own. They are addressed with a `#`, as in `table.main.sales.orders#customer_id`.

Data objects sit in folders that mirror the catalog: one folder per catalog, one folder per schema inside it. The filename is still the full `id`, so every link stays short and unique. Every other type is grouped in a folder by type.

```text
vault/
  data/
    main/                        one folder per catalog
      catalog.main.md
      sales/                     one folder per schema
        schema.main.sales.md
        table.main.sales.orders.md
        volume.main.sales.landing.md
        function.main.sales.net_revenue.md
        model.main.sales.churn.md
  domains/       domain.sales.md
  terms/         term.net-revenue.md
  metrics/       metric.net-revenue.md
  processes/     process.order-to-cash.md
  products/      product.sales-360.md
  policies/      policy.mask-personal-data.md
  tags/          tag.sensitivity.md
  reports/       report.weekly-sales.md
  dashboards/    dashboard.sales-overview.md
  jobs/          job.orders-daily-load.md
  apps/          app.metadata-editor.md
  agents/        agent.data-concierge.md
  systems/       system.order-management.md
  people/        person.jdoe.md
  groups/        group.sales-analysts.md
  _templates/    one file per type, copied from this doc
  _schema/       validation schemas and vocabularies
  _generated/    sidecars and the manifest, written by the build
```

`_generated/manifest.jsonl` holds one line per object. Agents load that instead of parsing every file.

## Shared base

Every type starts from this file. The type templates below add fields to it. Only person and tag drop the few that make no sense for them.

```yaml
---
# identity
id: <type>.<natural-key>     # equals the filename; lowercase, dots and hyphens
uid:                         # Unity Catalog's object ID, or generated; never edit
type:                        # one registered type
name:                        # display name people recognise
status: draft                # draft | active | deprecated | retired

# placement
parent:                      # "[[id]]" of the one container, if the type has one
domain:                      # "[[domain.<name>]]"

# stewardship
owner:                       # "[[person.<handle>]]", exactly one person
stewards: []                 # people or groups who maintain the content

# meaning
summary:                     # one plain sentence, under 200 characters
tags: {}                     # governed keys only, e.g. certification, sensitivity
terms: []                    # "[[term.<name>]]" this object embodies

# review
review:
  last_reviewed:             # YYYY-MM-DD
  review_every_days: 180

# written by the sync job; never edit by hand
synced: {}
---

## Description
What this is, in the words a new consumer would use.

## How to use it
What it is good for, what it is not for, and questions it answers.

## Known issues and caveats
Anything a consumer must know before trusting it.

## Related
Links that no frontmatter field captures.
```

For objects that exist in Unity Catalog, four fields are pushed to it and everything else stays on the page and in the manifest.

| Field in the file | Lands in Unity Catalog as |
| --- | --- |
| `summary` plus the Description section | the object's comment |
| `tags` | the object's tags |
| `columns[].description` | the column's comment |
| `columns[].tags` | the column's tags |

The body headings are fixed so that a machine can pull one section by name. Add headings below them, never rename them.

## Data object templates

These six types mirror Unity Catalog objects one to one, so the sync job can create a stub file the day an object appears.

### Catalog

```yaml
---
id: catalog.main
uid:
type: catalog
name: Main
status: active
parent:
domain:
owner: "[[person.jdoe]]"
stewards: []
summary: Production catalog for certified, consumer-ready data.
tags:
  environment: prod
terms: []

environment: prod            # dev | test | prod
purpose:                     # what belongs here and what does not
access:
  how_to_request:            # link or instruction
  default_audience: []       # "[[group.<name>]]"

review:
  last_reviewed:
  review_every_days: 365
synced:
  fqn: main
---

## Description
## What belongs here
## How to get access
## Known issues and caveats
```

### Schema

```yaml
---
id: schema.main.sales
uid:
type: schema
name: Sales
status: active
parent: "[[catalog.main]]"
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: ["[[group.sales-data-stewards]]"]
summary: Curated sales tables ready for reporting.
tags: {}
terms: []

layer: curated               # raw | cleansed | curated
naming_conventions:          # prefixes, suffixes, casing
access:
  how_to_request:
  default_audience: []

review:
  last_reviewed:
  review_every_days: 180
synced:
  fqn: main.sales
---

## Description
## What belongs here
## How to use it
## Known issues and caveats
```

### Table or view

```yaml
---
id: table.main.sales.orders
uid:
type: table
subtype: table               # table | view | materialized_view | streaming_table
name: Orders
status: active
parent: "[[schema.main.sales]]"
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: ["[[group.sales-data-stewards]]"]
summary: One row per customer order, refreshed daily.
tags:
  certification: certified
  sensitivity: internal
terms: ["[[term.order]]"]

grain: One row per order_id
source_system: "[[system.order-management]]"
produced_by: "[[job.orders-daily-load]]"
upstream: []                 # only what automatic lineage cannot see
sla:
  freshness: Daily by 06:00
  retention:
usage:
  good_for: []
  not_for: []
  sample_questions: []

columns:                     # business meaning only; types live in synced
  - name: order_id
    description: Unique identifier for an order.
    key: primary             # primary | foreign | none
    tags: {}
    terms: []
  - name: customer_id
    description: The customer who placed the order.
    key: foreign
    references: "[[table.main.sales.customers#customer_id]]"
    tags: {}
    terms: ["[[term.customer]]"]

review:
  last_reviewed:
  review_every_days: 180
synced:
  fqn: main.sales.orders
  columns: []                # name, data_type, nullable, position
  lineage_upstream: []
  lineage_downstream: []
---

## Description
## How to use it
## Business rules
## Known issues and caveats
## Related
```

When a new column appears in Unity Catalog, the bot adds a stub to `columns` with an empty description. An empty description then shows up as a gap on the page and blocks certification.

Columns stay inline however wide the table is, so one file always holds the whole table.

### Volume

```yaml
---
id: volume.main.sales.landing
uid:
type: volume
subtype: managed             # managed | external
name: Sales landing files
status: active
parent: "[[schema.main.sales]]"
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Raw order files as they arrive from the source system.
tags:
  sensitivity: internal
terms: []

contents:                    # what kinds of file live here
file_formats: []             # csv | json | parquet | pdf | other
layout:                      # folder convention, e.g. one folder per day
source_system: "[[system.order-management]]"
consumed_by: []              # "[[job.<name>]]"
retention:

review:
  last_reviewed:
  review_every_days: 180
synced:
  fqn: main.sales.landing
  storage_location:
---

## Description
## What is in it
## How to use it
## Known issues and caveats
```

### Function

```yaml
---
id: function.main.sales.net_revenue
uid:
type: function
subtype: sql                 # sql | python
name: Net revenue calculation
status: active
parent: "[[schema.main.sales]]"
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Returns net revenue for one order line.
tags: {}
terms: ["[[term.net-revenue]]"]

purpose: calculation         # calculation | row_filter | column_mask | agent_tool
parameters:                  # business meaning only; types live in synced
  - name: order_line_id
    description: The order line to calculate for.
returns:                     # what comes back, in plain words
usage:
  good_for: []
  not_for: []

review:
  last_reviewed:
  review_every_days: 180
synced:
  fqn: main.sales.net_revenue
  signature:
---

## Description
## How to use it
## Business rules
## Known issues and caveats
```

### Model

```yaml
---
id: model.main.sales.churn
uid:
type: model
name: Customer churn model
status: active
parent: "[[schema.main.sales]]"
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Scores each customer's chance of leaving within 90 days.
tags:
  sensitivity: internal
terms: []

task: classification         # classification | regression | forecasting | generative | other
intended_use:
not_intended_for:
training_data: []            # "[[table...]]"
features: []                 # tables, or columns as "[[table...#column]]"
outputs:                     # what a prediction means
evaluation:                  # headline measure, and where full results live
serving: batch               # batch | endpoint | none
risk_tier: medium            # low | medium | high

review:
  last_reviewed:
  review_every_days: 180
synced:
  fqn: main.sales.churn
  versions: []               # version, alias, created
---

## Description
## Intended use and limits
## How it was built
## Known issues and caveats
```

## Business object templates

These five types carry the business meaning, and each one links down to the technical objects that implement it.

### Domain

```yaml
---
id: domain.sales
uid:
type: domain
name: Sales
status: active
parent:                      # "[[domain.<broader>]]" for a sub-domain
owner: "[[person.jdoe]]"
stewards: []
summary: Everything about orders, pricing and revenue.
tags: {}

scope:
  includes: []
  excludes: []
intake:                      # where requests for this domain go

review:
  last_reviewed:
  review_every_days: 365
synced: {}
---

## Description
## What this domain covers
## Questions this domain answers
## Who to ask
```

### Term

```yaml
---
id: term.net-revenue
uid:
type: term
name: Net revenue
status: active
parent:                      # "[[term.<broader>]]" for a narrower term
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Revenue after returns and discounts.
tags: {}

definition:                  # the single agreed definition
synonyms: []
abbreviations: []
not_to_be_confused_with: []  # "[[term.<name>]]"
related: []
implemented_by: []           # tables, or columns as "[[table...#column]]"
used_in: []                  # "[[process.<name>]]"

review:
  last_reviewed:
  review_every_days: 365
synced: {}
---

## Definition
## Business rules
## Examples and counter-examples
## Known issues and caveats
```

### Metric

```yaml
---
id: metric.net-revenue
uid:
type: metric
name: Net revenue
status: active
parent:
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Total net revenue for a period.
tags:
  certification: certified
terms: ["[[term.net-revenue]]"]

formula:                     # in words, then the expression
unit:                        # currency | count | percent | duration
grain:                       # lowest level it is valid at
time_basis:                  # which date drives it
dimensions: []               # slices that are safe to use
filters: []                  # standard exclusions
direction: up_is_good        # up_is_good | down_is_good | neutral
sources: []                  # "[[table...]]"
usage:
  good_for: []
  not_for: []
  sample_questions: []

review:
  last_reviewed:
  review_every_days: 180
synced:
  fqn:                       # the metric object in the platform, if one exists
---

## Definition
## Calculation
## How to use it
## Known issues and caveats
```

### Process

```yaml
---
id: process.order-to-cash
uid:
type: process
name: Order to cash
status: active
parent:                      # "[[process.<broader>]]" for a sub-process
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: From a placed order to money received.
tags: {}
terms: []

steps:
  - name: Order captured
    actor:                   # "[[group.<name>]]" or a role
    systems: []              # "[[system.<name>]]"
    produces: []             # "[[table...]]"
    terms: []
carried_out_by: []           # "[[job.<name>]]" technical processes behind it

review:
  last_reviewed:
  review_every_days: 365
synced: {}
---

## Description
## Steps
## Where the data comes from
## Known issues and caveats
```

### Data product

```yaml
---
id: product.sales-360
uid:
type: product
name: Sales 360
status: active
parent:
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Certified tables, metrics and dashboards for sales reporting.
tags:
  certification: certified
terms: []

audience: []                 # "[[group.<name>]]"
members: []                  # tables, metrics, dashboards, reports
interfaces: []               # sql | dashboard | app | api | file
sla:
  freshness:
  support_channel:
access:
  how_to_request:
version:

review:
  last_reviewed:
  review_every_days: 180
synced: {}
---

## Description
## What is included
## How to get started
## Known issues and caveats
## Change log
```

## Governance templates

Policies and tags get pages of their own, so a consumer can read what a tag means and which rule it triggers.

### Policy

```yaml
---
id: policy.mask-personal-data
uid:
type: policy
name: Mask personal data
status: active
parent:
domain:
owner: "[[person.jdoe]]"
stewards: []
summary: Personal data is masked for everyone outside approved groups.
tags: {}
terms: []

kind: masking                # access | masking | row_filter | retention | quality | certification
rule:                        # the rule in one plain sentence
applies_to:
  tags:                      # objects carrying these tags
    pii: direct
  objects: []                # or named objects
exceptions: []               # "[[group.<name>]]" exempt, each with a reason
enforced_by: []              # "[[function...]]" or the platform policy name
authority:                   # the standard or requirement behind it
effective_from:

review:
  last_reviewed:
  review_every_days: 365
synced: {}
---

## Description
## The rule
## Who it affects
## How to request an exception
```

### Tag

```yaml
---
id: tag.sensitivity
uid:
type: tag
name: Sensitivity
status: active
parent:
owner: "[[person.jdoe]]"
stewards: []
summary: How restricted an object or column is.

governed: true
applies_to: [catalog, schema, table, column, volume]
required_for_certification: true
who_can_assign: []           # "[[group.<name>]]"
values:                      # kept inline; addressed as id#value
  - value: public
    meaning: Safe to share outside the company.
  - value: internal
    meaning: For employees only.
  - value: confidential
    meaning: For named groups only.
  - value: restricted
    meaning: Needs explicit approval for each use.

review:
  last_reviewed:
  review_every_days: 365
synced:
  tag_key: sensitivity
---

## Description
## How to choose a value
## Examples
```

The validator builds its list of allowed tag keys and values from these files.

## Consumption and process templates

Reports and dashboards get a file even when another team owns them, because `managed_by` records who runs each one.

### Report

```yaml
---
id: report.weekly-sales
uid:
type: report
name: Weekly sales report
status: active
parent: "[[system.bi-tool]]"  # the tool that hosts it
domain: "[[domain.sales]]"
owner: "[[person.asmith]]"    # may sit outside your team
stewards: []
summary: Weekly sales by region, sent every Monday.
tags: {}
terms: []

managed_by: consumer         # platform | consumer
location:                    # URL or path
audience: []                 # "[[group.<name>]]"
schedule:                    # when it refreshes or is sent
sources: []                  # "[[table...]]"
metrics: []                  # "[[metric...]]"
criticality: medium          # low | medium | high

review:
  last_reviewed:
  review_every_days: 180
synced: {}
---

## Description
## How to use it
## Known issues and caveats
```

### Dashboard

```yaml
---
id: dashboard.sales-overview
uid:
type: dashboard
name: Sales overview
status: active
parent: "[[system.bi-tool]]"
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Daily view of orders, revenue and returns.
tags:
  certification: certified
terms: []

managed_by: platform         # platform | consumer
location:
audience: []
refresh:
sources: []
metrics: []
criticality: high
panels:                      # kept inline; addressed as id#panel-name
  - name: Revenue trend
    description:
    metrics: ["[[metric.net-revenue]]"]
    sources: []

review:
  last_reviewed:
  review_every_days: 180
synced:
  dashboard_id:
---

## Description
## How to read it
## Known issues and caveats
```

### Job

```yaml
---
id: job.orders-daily-load
uid:
type: job
name: Orders daily load
status: active
parent: "[[system.orchestrator]]"  # the system that runs it
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Loads yesterday's orders into the curated layer.
tags: {}
terms: []

trigger: scheduled           # scheduled | event | manual
schedule:
reads: []                    # "[[table...]]"
writes: []                   # "[[table...]]"
tasks:                       # kept inline; addressed as id#task-name
  - name: validate
    description:
    reads: []
    writes: []
sla:
  complete_by:
on_failure:
  contact:                   # "[[group.<name>]]"
  runbook:

review:
  last_reviewed:
  review_every_days: 180
synced:
  job_id:
  task_names: []
---

## Description
## What it does, step by step
## What to do when it fails
## Known issues and caveats
```

### System

```yaml
---
id: system.order-management
uid:
type: system
name: Order management system
status: active
parent:                      # "[[system.<larger>]]" for a module
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Source of record for customer orders.
tags: {}
terms: []

kind: source                 # source | platform | bi_tool | orchestrator | application
vendor:
environment: prod
interfaces: []               # how data leaves it: api | file | cdc | query
contacts:
  technical:
  business:

review:
  last_reviewed:
  review_every_days: 365
synced: {}
---

## Description
## What data it holds
## How data leaves it
## Known issues and caveats
```

### App

```yaml
---
id: app.metadata-editor
uid:
type: app
name: Metadata editor
status: active
parent: "[[system.data-platform]]"  # the system that hosts it
domain:
owner: "[[person.jdoe]]"
stewards: []
summary: Form for proposing descriptions and tags on tables and columns.
tags: {}
terms: []

managed_by: platform         # platform | consumer
location:
audience: []                 # "[[group.<name>]]"
reads: []                    # objects it reads
writes: []                   # objects it changes
calls: []                    # functions, models or agents it uses
support_channel:
criticality: medium          # low | medium | high

review:
  last_reviewed:
  review_every_days: 180
synced:
  app_id:
---

## Description
## How to use it
## Known issues and caveats
```

### Agent

```yaml
---
id: agent.data-concierge
uid:
type: agent
name: Data concierge
status: active
parent: "[[system.data-platform]]"  # the system that runs it
domain:
owner: "[[person.jdoe]]"
stewards: []
summary: Answers questions about where data lives and how to use it.
tags: {}
terms: []

purpose:
audience: []                 # "[[group.<name>]]"
runs_as:                     # the service identity it acts under
tools: []                    # functions, apps or other agents it may call
reads: []                    # objects it may read
writes: []                   # objects it may change; empty means read-only
grounded_on: []              # products, domains or terms it answers from
instructions:                # where its prompt and configuration live
human_approval:              # which actions wait for a person
escalation:                  # "[[group.<name>]]" when it cannot help
evaluation:                  # how its answers are checked, and how often
risk_tier: medium            # low | medium | high

review:
  last_reviewed:
  review_every_days: 90
synced:
  endpoint_id:
---

## Description
## What it can and cannot do
## How to use it
## Known issues and caveats
```

## People templates

A person file exists only for owners, stewards and contributors, and it holds work details only. A contributor is anyone with a merged change or an accepted suggestion. Both types are mostly written by the directory sync.

### Person

A person file has no `owner`, `domain` or `tags`. What they own, steward and contribute is generated from the other files.

```yaml
---
id: person.jdoe
uid:
type: person
name: Jane Doe
status: active               # active | inactive

role:                        # job role, as the directory states it
team:
manager:                     # "[[person.<handle>]]"
expertise: []                # domains or terms to ask this person about
preferred_contact:           # channel name, e.g. chat or email

synced:
  directory_id:
---

## About
Optional, written by the person.
```

When a person becomes inactive, validation fails for every object they own until a new owner is named.

### Group

```yaml
---
id: group.sales-analysts
uid:
type: group
subtype: directory_group     # directory_group | team | role
name: Sales analysts
status: active
parent:                      # "[[group.<larger>]]" when groups nest
domain: "[[domain.sales]]"
owner: "[[person.jdoe]]"
stewards: []
summary: Analysts who report on sales performance.
tags: {}

purpose:
how_to_join:
intended_access: []          # objects that membership is meant to open

review:
  last_reviewed:
  review_every_days: 365
synced:
  directory_id:
  members: []                # "[[person.<handle>]]"
  nested_groups: []
---

## Description
## Who should join
## What membership gives you
```

Membership is recorded once, on the group, by the sync. A person's list of groups is generated from it.

## Feedback

Feedback is an append-only managed Delta table in Databricks, keyed to an object's `uid`, and it is never written into the object file. A vote that had to be a reviewed commit would bury the record's history, so only an accepted suggestion touches the repo.

1. **Capture where people already are.** Each Confluence page carries its comments plus a short form for votes, ratings, suggestions and issues. Technical users can raise the same things in GitHub.
2. **Log it.** A job appends each item as one row to the `feedback_events` table. Rows are never updated or deleted.
3. **Roll it up.** A view, `feedback_rollup`, gives totals and open items per object. Pages and agents read the view.
4. **Promote what is accepted.** When an owner accepts a suggestion, the bot opens a pull request that changes the field and cites the event. Merging it appends a resolution event.

| Kind | What it captures | How it closes |
| --- | --- | --- |
| vote | Up or down on an object, or on someone's suggestion. One per person per target; the latest wins. | Stays open |
| rating | 1 to 5 on an object. One per person; the latest wins. | Stays open |
| comment | Free text, optionally a reply to another event. | Stays open |
| question | Something the owner should answer. | The owner's answer |
| suggestion | A proposed new value for one named field. | Accepted through a merged pull request, or declined with a reason |
| issue | Something wrong with the data or its metadata, with a severity. | The owner marks it resolved |
| resolution | The closing of a question, suggestion or issue. | Not applicable |

Votes and ratings are stored with the person who gave them and shown only as totals. Grant `feedback_events` to the metadata team alone and grant everyone the rollup view, which carries no names. Comments, questions, suggestions and issues show their author, because the owner has to reply to someone.

### Feedback event

One row of `feedback_events`, shown as YAML to read.

```yaml
event_id:                    # generated
kind: suggestion             # vote | rating | comment | question | suggestion | issue | resolution
object_uid:                  # the stable key
object_id: table.main.sales.orders
target: columns.customer_id.description   # optional field path or inline part
actor:                       # directory ID; the giver may have no person page
source: confluence           # confluence | app | github | agent
created_at: 2026-11-26T15:04:00Z
body: This should say it is the billing customer.
value: The billing customer who placed the order.
                             # vote: 1 or -1 | rating: 1-5 | suggestion: proposed value
severity:                    # issues only: low | medium | high
reply_to:                    # event_id, for threads and for votes on a suggestion
resolves:                    # event_id, on a resolution event
outcome:                     # accepted | declined | answered | resolved
ref:                         # pull request or commit that closed it
```

### Feedback rollup

One row of the `feedback_rollup` view, per object.

```yaml
object_id: table.main.sales.orders
object_uid:
votes:
  up: 14
  down: 1
rating:
  average: 4.3
  count: 9
open:
  questions: 1
  suggestions: 2
  issues: 0
last_feedback_at: 2026-11-25
recent: []                   # latest event_ids to show on the page
```

An agent that drafts a description enters it as a suggestion with `source: agent`. It then goes through the same owner approval as a person's suggestion.

## Vocabularies and validation

A pull request merges only when every check below passes, so the rules live in `_schema/` and run on every change.

| Vocabulary | Allowed values |
| --- | --- |
| `type` | catalog, schema, table, volume, function, model, domain, term, metric, process, product, policy, tag, report, dashboard, job, app, agent, system, person, group |
| `status` | draft, active, deprecated, retired (person: active, inactive) |
| `tags` keys and values | Defined by the tag files, which the sync checks against the governed tag list |
| `tags.certification` | none, candidate, certified |
| `tags.sensitivity` | public, internal, confidential, restricted |
| `criticality` | low, medium, high |
| `managed_by` | platform, consumer |

- **Shape.** The frontmatter validates against the schema for its `type`, and the fixed body headings are present.
- **Identity.** `id` equals the filename and starts with its type. `uid` is unique and unchanged from the previous commit.
- **Placement.** A data object sits in the catalog and schema folders that its `parent` names.
- **Links.** Every wikilink resolves to a file, and `parent` is a type the object model table allows.
- **Ownership.** `owner` is a person whose status is active.
- **Tags.** Every key and value is defined in a tag file.
- **Protected areas.** A human commit does not touch `synced` or `_generated/`.
- **Certification gate.** An object tagged certified has a summary, a Description, an owner, its required tags, and a description on every column.
- **Review date.** An overdue review raises a warning on the page and does not block a merge.

## Decisions

Seven choices are settled and built into the templates above. Confluence capture is the one item left to confirm.

| Decision | Settled as |
| --- | --- |
| Folders | Nested to mirror catalog and schema; every other type grouped by type |
| Wide tables | Columns always inline |
| Feedback store | A managed Delta table in Databricks, with a rollup view |
| `uid` for catalog objects | Unity Catalog's own object ID |
| Person pages | Owners, stewards and contributors only |
| Votes and ratings | Stored with who gave them; shown as totals |
| Types added | volume, function, model, policy, tag, app, agent |

### Confluence capture

The public API reads comments and likes, and emoji reactions look out of reach, so votes and ratings should come through the form.

- Page comments and inline comments can be read per page. Replies need a second call per comment.
- Like counts, and the users who liked, can be read for pages and for comments.
- Emoji reactions had no public endpoint when Atlassian staff last replied on the question in their developer forum.

Two things remain to check on your own site.

- [ ] A service account can be given read access to comments and likes.
- [ ] Whether your pages show likes or emoji reactions, since only likes are readable.

Sources: [comment endpoints](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-comment/), [like endpoints](https://developer.atlassian.com/cloud/confluence/rest/v2/api-group-like/), [replies to comments](https://community.developer.atlassian.com/t/confluence-rest-api-v2-get-footer-nested-comments-for-page/82487), [reactions in the API](https://community.developer.atlassian.com/t/how-do-you-access-reactions-from-the-content-api/57416).
