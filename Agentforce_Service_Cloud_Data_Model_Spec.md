# Nexora Systems — Service Cloud Agentforce Data Model

**Project:** Autonomous Customer Support & Case Resolution Platform  
**Sprint:** Service Cloud, Day 1  
**Purpose:** Source specification for generating Salesforce DX metadata for the three custom objects below.

> The accompanying Excel workbook, `Agentforce_Service_Cloud_Custom_Objects_Field_Spec.xlsx`, contains the same object and field inventory in filterable sheets. Treat this Markdown file and the workbook as the functional specification. Generate deployable Salesforce metadata from them; do not attempt to upload the Excel workbook to Salesforce as metadata.

## 1. Build requirements

Generate Salesforce DX metadata under:

```text
force-app/main/default/objects/
```

Create each custom object folder with:
- `<ObjectApiName>.object-meta.xml`
- `fields/<FieldApiName>.field-meta.xml` for every custom field.

Use the exact API names, field types, lengths, picklist values, defaults and relationships in this specification. Use valid Salesforce Metadata API XML for the current API version configured in `sfdx-project.json`.

For each custom object's standard `Name` field:
- Set `nameField.type` to `AutoNumber`.
- Use the display format specified below.
- Do not create a separate custom field for `Name`.

Do not invent extra fields, objects, validation rules, flows, Apex classes or permissions in this task. If a Salesforce metadata constraint requires a design change, explain it before changing the specification.

## 2. Custom objects

### 2.1 Support Action Audit

| Property | Value |
|---|---|
| Label | Support Action Audit |
| API name | `Support_Action_Audit__c` |
| Plural label | Support Action Audits |
| Record name type | Auto Number |
| Display format | `SA-{000000}` |
| Deployment status | Deployed |
| Sharing model | Private |

**Description:** Audit record for an action attempted or executed by an Agentforce agent. Treat this as an append-oriented audit object. Restrict edit and delete access to authorised administrators.

Fields:

| Field label | API name | Type | Length | Required | Default | Related to / values | Description |
|---|---|---|---:|---|---|---|---|
| Case | `Case__c` | Lookup Relationship | — | Yes | — | `Case` | Case associated with the agent action. |
| Agent Name | `Agent_Name__c` | Text | 80 | Yes | — | — | Name of the Agentforce agent or automation that initiated the action. |
| Action Name | `Action_Name__c` | Text | 100 | Yes | — | — | Stable action identifier, such as `Route_Case` or `Get_Case_Status`. |
| Action Status | `Action_Status__c` | Picklist | — | Yes | `Requested` | See picklist values below | Lifecycle outcome of the action. |
| Request Summary | `Request_Summary__c` | Long Text Area | 32,768 | No | — | — | Sanitised summary of the request. Do not store secrets or unnecessary personal data. |
| Result Summary | `Result_Summary__c` | Long Text Area | 32,768 | No | — | — | Sanitised summary of the action result or failure. |
| Requires Approval | `Requires_Approval__c` | Checkbox | — | Yes | `false` | — | Whether human approval is required before the action can proceed. |
| Correlation ID | `Correlation_Id__c` | Text | 100 | No | — | External ID: Yes; Unique: No | Correlates agent requests, asynchronous processing and integration logs. |
| Executed At | `Executed_At__c` | Date/Time | — | No | — | — | Timestamp when the action completed or failed. Leave blank while only requested. |

### 2.2 Support Routing Log

| Property | Value |
|---|---|
| Label | Support Routing Log |
| API name | `Support_Routing_Log__c` |
| Plural label | Support Routing Logs |
| Record name type | Auto Number |
| Display format | `SRL-{000000}` |
| Deployment status | Deployed |
| Sharing model | Private |

**Description:** Records case ownership and routing decisions, including the reason and outcome.

Fields:

| Field label | API name | Type | Length | Required | Default | Related to / values | Description |
|---|---|---|---:|---|---|---|---|
| Case | `Case__c` | Lookup Relationship | — | Yes | — | `Case` | Case whose ownership or routing was evaluated. |
| Previous Owner | `Previous_Owner__c` | Lookup Relationship | — | No | — | `User` | User who owned the case before routing. Optional for first assignment or queue-to-user transitions. |
| New Owner | `New_Owner__c` | Lookup Relationship | — | No | — | `User` | User receiving the case. This initial field models User owners only. |
| Routing Reason | `Routing_Reason__c` | Long Text Area | 32,768 | Yes | — | — | Business reason or rule used to route the case. |
| Routing Status | `Routing_Status__c` | Picklist | — | Yes | `Pending` | See picklist values below | Outcome of the routing attempt. |
| Routed At | `Routed_At__c` | Date/Time | — | No | — | — | Timestamp when the routing decision was applied. |

**Important owner-model limitation:** Salesforce Case ownership can be assigned to either a User or a Queue, but the two owner lookup fields above reference `User` only. Do not silently treat them as supporting queues. For this first version, retain the specified fields and document the limitation. We can later extend the routing-log design to represent Queue ownership, for example with an owner type plus a carefully validated owner ID strategy, or separate User and Group lookups.

### 2.3 Support Interaction

| Property | Value |
|---|---|
| Label | Support Interaction |
| API name | `Support_Interaction__c` |
| Plural label | Support Interactions |
| Record name type | Auto Number |
| Display format | `SI-{000000}` |
| Deployment status | Deployed |
| Sharing model | Controlled by Parent |

**Description:** Captures an individual customer interaction associated with a case and, where known, a contact.

Fields:

| Field label | API name | Type | Length | Required | Default | Related to / values | Description |
|---|---|---|---:|---|---|---|---|
| Case | `Case__c` | Lookup Relationship | — | Yes | — | `Case` | Case associated with this interaction. |
| Contact | `Contact__c` | Lookup Relationship | — | No | — | `Contact` | Customer contact involved, when identified. |
| Channel | `Channel__c` | Picklist | — | Yes | — | See picklist values below | Channel through which the interaction occurred. |
| Interaction Summary | `Interaction_Summary__c` | Long Text Area | 32,768 | No | — | — | Concise interaction summary. Avoid storing full sensitive transcripts without a justified retention policy. |
| Sentiment | `Sentiment__c` | Picklist | — | No | — | See picklist values below | Optional high-level sentiment classification. |
| Interaction Status | `Interaction_Status__c` | Picklist | — | Yes | `Completed` | See picklist values below | Processing status of the interaction record. |
| Interaction Date | `Interaction_Date__c` | Date/Time | — | Yes | — | — | When the interaction took place. |

## 3. Picklist values

Create restricted picklists with the exact active values below.

| Picklist field | Values |
|---|---|
| `Action_Status__c` | `Requested`, `In Progress`, `Succeeded`, `Failed`, `Rejected`, `Awaiting Approval` |
| `Routing_Status__c` | `Pending`, `Routed`, `Failed`, `Skipped` |
| `Channel__c` | `Web`, `Email`, `Chat`, `Phone` |
| `Sentiment__c` | `Positive`, `Neutral`, `Negative`, `Unknown` |
| `Interaction_Status__c` | `Initiated`, `In Progress`, `Completed`, `Failed` |

## 4. Relationships

```text
Account 1 ─── * Contact
Account 1 ─── * Case
Contact 1 ─── * Case
Account 1 ─── * Asset
Asset   1 ─── * Case             (optional relationship on Case, where configured)
Case    1 ─── * Support_Action_Audit__c
Case    1 ─── * Support_Routing_Log__c
Case    1 ─── * Support_Interaction__c
Contact 1 ─── * Support_Interaction__c
```

The standard objects `Account`, `Contact`, `Case`, `Asset`, `Product2`, `Entitlement`, `User` and Salesforce Knowledge are used by the solution; they are not to be created by this task.

## 5. Build and deployment guidance

1. Inspect the existing repository and `sfdx-project.json` before writing files.
2. Create the three custom object metadata definitions and their field metadata.
3. Use `Lookup` field metadata with the correct `referenceTo` values for relationships.
4. Use `Text`, `LongTextArea`, `Checkbox`, `DateTime` and `Picklist` field metadata types as appropriate.
5. Configure the Correlation ID field as an External ID, but not Unique.
6. Use the specified picklist values and defaults.
7. Check metadata XML validity and Salesforce naming constraints.
8. Do not overwrite unrelated project files.
9. Show a concise list of files created and any assumptions or metadata limitations.
10. Do not deploy until the user explicitly asks to deploy.

After generation, the expected object-folder structure is:

```text
force-app/main/default/objects/
├── Support_Action_Audit__c/
│   ├── Support_Action_Audit__c.object-meta.xml
│   └── fields/
├── Support_Routing_Log__c/
│   ├── Support_Routing_Log__c.object-meta.xml
│   └── fields/
└── Support_Interaction__c/
    ├── Support_Interaction__c.object-meta.xml
    └── fields/
```

## 6. Security and data-handling notes

- Keep audit and routing records visible only to appropriate support roles.
- Restrict edit/delete permissions on audit history.
- Enforce CRUD, field-level security and record access in Apex and agent actions.
- Store only the minimum information needed to support the workflow.
- Never store passwords, access tokens, payment-card data or other secrets in summaries.
- Do not assume that hiding a field in the UI secures it from Apex or an agent action.

## 7. Out of scope for this metadata generation

Do not create these yet:
- Apex classes or triggers
- Flows
- Permission sets or profiles
- Custom Metadata Types for routing rules
- Lightning Web Components
- Agentforce agents or topics/subagents/actions
- Page layouts, Lightning record pages or tabs
- Validation rules

These will be implemented in later Day 1/Day 2 tasks after we review the generated object metadata.
