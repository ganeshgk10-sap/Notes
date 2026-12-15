# SAP Architecture Governance Application
## Step-by-step build guide: SharePoint + Power Automate + Jira

Prepared 15 December 2026. This is a proposed implementation design based on the two supplied files; it is not a configured or tested tenant deployment.

## 1. Scope and design baseline

The supplied SAP governance HTML defines ten phases: organization, principles, boundary systems, SharePoint portal, intake, four checkpoints, repository, metrics, exceptions, and governance cadence. The executive presentation adds risk-based routing, approval branches, version-specific decisions, proposed SLAs, exception reminders, and an illustrative four-week pilot. Jira integration is requested by the user but is not designed in either source; the Jira model and automation below are proposed additions.

Treat references in the HTML to internal integration strategy documents as unverified context: those internal documents were not supplied. Its sample boundary systems are examples to validate with owners, not confirmed inventory. The deck's request to authorize a pilot is a leadership proposal, not authorization to change a tenant.

Assumptions: SharePoint Online, Power Automate cloud flows, Microsoft 365 identities, and Jira Cloud with a company-managed project. Adapt connectivity and workflow configuration if Jira Data Center is required. Start with SharePoint's native list forms; Power Apps and Power BI are optional additions. No custom web front end is required for the pilot.

### System ownership

| Platform | Owns | Does not determine |
|---|---|---|
| SharePoint | Submitted design snapshots, governance state, reviewer evidence, ADRs, exceptions, gate results | SAP transport execution |
| Power Automate | Validation, routing, approvals, reminders, Jira synchronization, operational alerts | Human risk acceptance |
| Jira | Implementation tasks, condition-remediation tasks, technical-debt work, delivery progress | Final architecture approval |
| SAP/release process | Transport or deployment permission and execution | ARB decision records |

Lifecycle:

`Submission → Screening → Domain review → ARB decision → Implementation → G2/G3/G4 validation → Closed`

G1 is the design decision. Rework creates a new review round. Rejection closes the review with a recorded rationale. A conditional decision creates owned actions and only permits the activities expressly authorized in that decision.

## 2. Establish ownership, environments, and access

1. Nominate the executive sponsor, ARB chair, SAP/enterprise architect, integration lead, development lead, security architect, BASIS lead, business owner, and boundary-system owners.
2. Ratify a charter covering decision authority, mandatory reviewers, conflicts of interest, substitute approvers, escalation, exception acceptance, and material design changes.
3. Select representative pilot cases: standard SAP change, new interface, Clean Core deviation, and a critical boundary-system integration.
4. Provision DEV, TEST, and PROD SharePoint sites and Power Platform environments according to your platform team's deployment policy. Keep pilot data out of PROD until UAT is complete.
5. Assign a managed automation identity with only the required site and Jira project permissions; nominate at least two operational flow owners. Use the identity/connection type supported by each connector rather than assuming service-principal support.
6. Confirm SharePoint access, Power Automate licensing, Jira licenses for delivery users, and optional Power BI sharing rights. The Microsoft Jira connector is Premium in Power Automate. Have the licensing administrator select the appropriate user/process licensing model; Microsoft 365 entitlement alone should not be assumed sufficient. [Microsoft Jira connector](https://learn.microsoft.com/en-us/connectors/jira/)
7. Have the Power Platform administrator confirm that SharePoint, Approvals, Outlook/Teams, and Jira can exchange data under the tenant's data-loss-prevention policy.
8. Agree retention, external-sharing restrictions, data classification, and whether regulated record/e-signature requirements apply. This guide does not establish validation for a regulated process.

Deliverable: named owners, approved charter, environment access, connection ownership, and pilot cases.

## 3. Create the SharePoint portal

1. In SharePoint, choose **Create site → Team site** and name it **SAP Architecture Governance Portal**. A communication site is also possible if your tenant's publishing/access model favors it.
2. Configure navigation: Home; Submit a Review; Review Pipeline; My Reviews; Standards; Boundary Systems; Integration Inventory; ADRs; Exceptions; Compliance; Operations.
3. Create a home page using Quick Links, List, and Document Library web parts.
4. Add links to the Jira project and ARB meeting calendar.
5. Create views for My Submissions, Awaiting Screening, My Pending Reviews, High/Critical Requests, Active Conditions, Expiring Exceptions, and Failed Integrations.
6. Use status formatting to aid navigation. Formatting and filtered views are presentation features, not access controls.

## 4. Create document libraries

Use **Site contents → New → Document library**.

| Library | Contents | Suggested metadata |
|---|---|---|
| Architecture Standards | Clean Core, development, integration, security, naming standards | Domain, StandardID, Owner, EffectiveDate, ReviewDate, PublishedStatus |
| Working Designs | Functional/technical specifications, interface designs, solution diagrams | SubmissionID, RequestRef, DocumentType, Owner |
| Review Baselines | Restricted copies of each submitted design package | RequestID, ReviewRound, BaselineID, SourceFileID, SourceVersion, CapturedAt |
| Architecture Decisions | ADR documents, decision packages, superseding decisions | RequestID, DecisionID, ReviewRound, Outcome, DecisionDate, BaselineID |
| Compliance Evidence | ATC outputs, interface test results, monitoring/rollback evidence | RequestID, Gate, EvidenceDate, SourceSystem, EvidenceOwner |

Enable version history for libraries and lists. Set retention according to policy. A versioned library is not automatically immutable: restrict edits to captured baselines and final ADRs; apply records-management controls where required.

For each submission, copy the actual files into Review Baselines. Do not approve a mutable Working Designs link. Record the original file identifier and version as well as the restricted baseline URL. If the package contains multiple files, create a manifest identifying every file/version and tie the approval to that manifest.

## 5. Create the SharePoint data model

For each list: **Site contents → New → List → Blank list**, then **Add column**. Create technical/internal column names without spaces first; friendly display names can be added afterward. Dates used in automation should include time where relevant. Use a single-line text column with **Enforce unique values** for each key described as unique.

Separate user-entered submission data from authoritative governance data. This makes the access model feasible without relying on unsupported column-level permissions.

### 5.1 Architecture Submissions — requester input

| Internal name | Type | Purpose |
|---|---|---|
| ID | Built-in number | SharePoint-generated submission identifier |
| Title | Text | Review title |
| ProjectName | Text | SAP project/workstream |
| BusinessArea | Choice | Your approved business areas |
| DevelopmentType | Choice | Configuration; ABAP Cloud/RAP; BTP extension; Integration; Other |
| ChangeSummary | Multiple lines | Business need and proposed change |
| SAPStandardAssessment | Multiple lines | Standard option considered and reason for custom work |
| CoreImpact | Choice | None; Extension; Core modification |
| DataClassification | Choice | Tenant-approved classifications |
| RegulatoryImpact | Yes/No | Screening input, not an automatic regulatory conclusion |
| BoundarySystems | Lookup, multiple | Boundary Systems Registry |
| DesignPackageURL | Hyperlink | Working design package to snapshot |
| ExistingRequestID | Text, optional | Required only for a rework submission |
| RelatedDeliveryKey | Text, optional | Existing Jira epic/task if applicable |
| NeededBy | Date | Requested decision date |

Use built-in **Created By** as the authenticated submitter. Do not accept a user-editable Requestor field as proof of identity. For a rework round, create a new submission item referencing the existing request. This preserves history and lets the pilot use a simple **When an item is created** trigger without edit-trigger loops.

### 5.2 Architecture Requests — restricted master

| Internal name | Type | Purpose |
|---|---|---|
| RequestID | Unique text | Stable identifier such as ARB-000123 |
| LatestSubmissionID | Number | Most recent accepted submission |
| Title, ProjectName | Text | Validated summary |
| Requestor, ArchitectOwner | Person | Authenticated requester and responsible architect |
| GovernanceStatus | Choice | Screening; DomainReview; ARBDecision; Rework; Rejected; Implementation; Validation; Closed; Withdrawn |
| RiskRating | Choice | Low; Medium; High; Critical |
| ReviewRound | Number | Start at 1; increment for accepted rework/material change |
| BaselineID, BaselineURL | Text; Hyperlink | Exact package under review |
| SubmittedAt, DecisionAt, ClosedAt | Date/time | Metric timestamps |
| StageDueAt | Date/time | Working-calendar deadline |
| CurrentDecisionID | Text | Link to current authoritative decision |
| JiraGovernanceKey, JiraURL | Text; Hyperlink | Linked governance work item |
| LastSyncAt | Date/time | Latest successful synchronization |
| IntegrationStatus | Choice | Pending; InProgress; Synced; Error; UnknownOutcome |

### 5.3 Review Tasks

`TaskKey` (unique text: RequestID|Round|Stage|Domain|ReviewerID), `RequestID` (indexed text), `ReviewRound` (number), `Stage` (Screening/Domain/Decision/Gate), `Domain` (choice), `AssignedTo` (Person), `Mandatory` (Yes/No), `BaselineID` (text), `ApprovalID` (text), `TaskStatus` (Pending/InProgress/Responded/TimedOut/Superseded), `Response` (text), `Comments` (multiple lines), `CreatedAt`, `DueAt`, `RespondedAt`, and `Responder` (Person/text identity).

### 5.4 Decision Register

`DecisionID` (unique text), `RequestID`, `ReviewRound`, `BaselineID`, `Outcome` (Approve/ApproveWithConditions/Rework/Reject), `DecisionAuthority`, `AuthorityRole`, `DecisionAt`, `Rationale`, `ADRURL`, `SupersedesDecisionID`, `PermittedActivity` (text), and `PreReleaseConditionsRequired` (Yes/No).

Do not overwrite a past decision. A later decision references the earlier decision through SupersedesDecisionID.

### 5.5 Architecture Exceptions

`ExceptionID` (unique text), `RequestID`, `DecisionID`, `PrincipleOrStandard`, `BusinessJustification`, `RiskRating`, `MitigationPlan`, `MitigationOwner` (Person), `RiskApprover` (Person), `AcceptedAt`, `ExpiryDate`, `ExceptionStatus` (Proposed/Accepted/Expired/Closed/Superseded), `JiraRemediationKey`, `ClosureEvidenceURL`, and `LastReminderAt`.

An exception becomes Accepted only after its designated authority accepts the risk. An architecture approval does not silently authorize an exception.

### 5.6 Gate Checks

`GateKey` (unique text: RequestID|Round|Gate|ControlID), `RequestID`, `ReviewRound`, `BaselineID`, `Gate` (G1/G2/G3/G4), `ControlID`, `Result` (Pending/Pass/Fail/NotApplicable), `Assessor`, `AssessedAt`, `EvidenceURL`, `ExceptionID`, and `NotApplicableRationale`.

### 5.7 Boundary Systems Registry

`SystemID` (unique text), `Title` (system name), `SystemType`, `BusinessOwner` (Person), `TechnicalOwner` (Person), `AuthenticationMethod`, `Criticality`, `DataClassification`, `IntegrationTechnology`, `SupportModel`, `LifecycleStatus`, and `InterfaceCount` (maintained from inventory).

### 5.8 Integration Inventory

`InterfaceID` (unique text), `Title`, `SourceSystem`, `TargetSystem` (lookups to registry), `InterfaceOwner`, `Pattern` (API/Event/RFC/IDoc/File), `Technology`, `SAPAPIReference`, `ReuseClassification`, `MonitoringURL`, `LifecycleStatus`, `RequestID`, and `JiraDeliveryKey`.

### 5.9 Reviewer Matrix

`RuleID` (unique text), `Active` (Yes/No), `RiskTier`, `DevelopmentType`, `Domain`, `Reviewer` (Person), `BackupReviewer` (Person), `Mandatory` (Yes/No), `DecisionAuthority` (Person), `DueBusinessDays` (number), `EffectiveFrom`, and `EffectiveTo`.

### 5.10 Governance Actions

`ActionID` (unique text), `RequestID`, `ReviewRound`, `DecisionID`, `ActionType` (Condition/Remediation/TechnicalDebt), `Description`, `Owner`, `DueDate`, `BlocksGate` (None/G2/G3/G4), `JiraKey`, `DeliveryStatus`, `VerificationStatus` (Pending/Accepted/Rejected), `VerifiedBy`, `VerifiedAt`, and `EvidenceURL`.

### 5.11 Supporting lists

| List | Minimum fields |
|---|---|
| Integration Jobs | JobKey (unique), RequestID, EntityID, Operation, PayloadVersion, JobStatus, AttemptCount, LeaseUntil, JiraKey, LastError, NextAttemptAt |
| Governance History | EventKey (unique), RequestID, ReviewRound, EntityID, EventType, Actor, Timestamp, OldValue, NewValue, BaselineID, FlowRunURL |
| Business Calendar | CalendarDate (unique date/text key), IsWorkingDay, Region, HolidayName |

Index RequestID, GovernanceStatus, TaskStatus, DueAt, ExpiryDate, JobStatus, and NextAttemptAt on the lists where used. Create filtered operational views rather than loading all history. SharePoint's 5,000-item view threshold is a query/design constraint, not the maximum list capacity. [Microsoft list guidance](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/lists-and-libraries/fails-filtering-sharepoint-column)

## 6. Configure permissions before building flows

| Role | Submission and working design access | Governance access |
|---|---|---|
| Requester | Add submissions; read own items; prepare own working designs | Read permitted requests/decisions; no master-record editing |
| Domain reviewer | Read assigned baseline | Respond through assigned approval; no direct decision-register editing |
| Architect/chair | Read packages; maintain authorized configuration | Perform screening/decisions through controlled flows |
| Automation identity | Required create/read/update access | Maintain master records, tasks, decisions, history, and integration jobs |
| Auditor | Read approved scope | Read ADRs, evidence, history; no editing |
| Site/platform administrator | Administrative access | Privileged and audited |

1. Break permission inheritance on protected lists/libraries.
2. Remove broad Members/Edit permissions from those resources; check effective permissions, including Microsoft 365 group membership.
3. For Architecture Submissions, configure item-level read access and an add/read permission level that does not allow editing/deleting accepted submissions. Submit corrections as a new item.
4. Restrict working-design folders by project when required. Use restricted libraries/sites for sensitive populations rather than creating unlimited unique item permissions.
5. Grant only the automation identity write access to Decision Register and Governance History in normal operation. Authorized administrators remain privileged; this is not absolute immutability.
6. Validate access by opening a direct list URL and attempting API operations using a requester account. Hidden fields, JSON formatting, and Power Apps DisplayMode settings are not security boundaries.

SharePoint permissions operate at site/list/item scopes; the separated model follows those scopes. [Microsoft permissions documentation](https://learn.microsoft.com/en-us/sharepoint/understanding-permission-levels)

## 7. Configure the Jira project

1. Have the Jira administrator create a company-managed project, for example **SAP Architecture Governance**, key **ARB**.
2. Add issue/work-item types: **Architecture Review**, **Architecture Condition**, **Architecture Exception**, and **Technical Debt**. Existing Task types can be used initially if custom types would delay the pilot.
3. Create governance workflow statuses: Submitted → Screening → Domain Review → ARB Decision → Approved / Approved with Conditions / Rework / Rejected → Implementation → Compliance Validation → Closed. Treat the Jira status as a projection of SharePoint governance state.
4. Use existing delivery projects for Stories/Tasks implementing the design. Link them to the ARB issue. If those projects are unavailable during the pilot, use Tasks in ARB and document the later migration.
5. Add fields: ARB Request ID; Review Round; Baseline ID; Governance Outcome; Decision ID; ADR URL; Risk Tier; Exception Expiry; SharePoint URL; Gate Clearance; Last Governance Sync.
6. Use issue links for delivery work and remediation. Only use native parent/subtask relationships where the project's issue hierarchy supports them; arbitrary standard issue types cannot all be children of one another.
7. Configure screens, required fields, issue security, and project roles. Do not copy sensitive baseline contents into broadly visible Jira descriptions; link to the authorized SharePoint package.
8. Add a dedicated **Governance Sync** identity/role. Restrict governance transitions to that identity or an explicitly controlled administrator role.
9. Confirm transition IDs in each environment. IDs are configuration-specific and must not be copied blindly between TEST and PROD.

### Governance fields and release transitions

A Jira field saying Approved is only a mirror. Jira Cloud does not provide general native per-field editing restrictions; removing a field from the Edit screen alone does not prove it is protected from every write path. Keep authoritative approvals in SharePoint and test the API as well as the UI. [Atlassian field restriction guidance](https://support.atlassian.com/jira/kb/how-to-restrict-field-editing-to-specific-users-in-jira-cloud/)

For the pilot, let the release manager verify the current SharePoint decision, design round, G4 checks, and exceptions before release. If implementing a Jira release gate, restrict the clearance transition to the integration identity and have its flow re-read authoritative records immediately before execution. Add workflow conditions on relevant gate fields as an additional check, not as a substitute for controlling who can execute the transition. Apply restrictions to every alternate/global path to the released status. A downstream pipeline or SAP transport system still needs its own integration/check. [Atlassian workflow conditions](https://support.atlassian.com/jira/kb/how-to-allow-workflow-transitions-based-on-field-values/)

## 8. Create the Power Automate solution and connections

1. In Power Automate, select DEV → **Solutions → New solution**, for example `SAPArchitectureGovernance`.
2. Create connection references for SharePoint, Approvals, Outlook and/or Teams, and Jira.
3. Create environment variables for SiteURL, JiraInstance, JiraProjectKey, environment-specific list identifiers, notification mailbox, calendar region, and timeout/escalation settings. Do not store API tokens in plain-text environment variables or list columns.
4. Configure the supported Jira authentication method with the managed integration account; test a harmless create/read/update cycle in DEV.
5. Use the currently supported connector actions: **Create a new issue (V3)**, **Edit Issue (V2)**, and the available read/comment actions. If your environment does not expose a required field/transition, validate a supported Jira REST/custom-connector approach with the platform team before depending on it. The older create actions are deprecated. [Connector reference](https://learn.microsoft.com/en-us/connectors/jira/)
6. Export/import the solution through TEST to PROD and map target connection references/environment variables. Provision SharePoint lists/libraries and Jira configuration separately; a flow solution does not automatically deploy them. [Microsoft solution flows](https://learn.microsoft.com/en-us/power-automate/create-flow-solution), [environment variables](https://learn.microsoft.com/en-us/power-automate/environment-variables)

## 9. Build flow F01 — submission and baseline capture

**Trigger:** SharePoint → **When an item is created**, Architecture Submissions.

1. **Get item** and read its Created By identity.
2. Validate required business information, package existence/access, and boundary-system ownership. Reject broken links and packages outside the approved source library/site.
3. Create an ingestion key `Submission|<submission ID>` in Integration Jobs using unique-value enforcement. If it already exists, resume/reconcile the existing job rather than processing the submission twice. Claim this before creating a master request.
4. For a new request, create the restricted Architecture Requests record and store its ID back on the ingestion job immediately. If a create response is uncertain, reconcile by LatestSubmissionID before repeating the create. Build the RequestID from the request's built-in ID. Example expression after an action named Create_Request:

   `concat('ARB-', formatNumber(outputs('Create_Request')?['body/ID'], '000000'))`

   SharePoint supplies the numeric ID; there is no need for a competing custom auto-number counter. If several sites will feed one register, add an agreed site/program prefix.
5. For a rework submission, locate ExistingRequestID and verify that Created By is the original requester or an authorized delegate, and the current request is Rework. Do not let a supplied request reference authorize access or resubmission. Attach the accepted request ID to the ingestion job.
6. Set ReviewRound = 1 for a new request, or increment it for accepted rework. Record the accepted submission ID. Rework acceptance must be serialized for that request so two submissions cannot claim the same round.
7. Capture the design files and manifest in Review Baselines. Record source versions and baseline links. Verify file versions remained consistent during capture; if they changed mid-copy, stop and recapture instead of approving a mixed package.
8. Set GovernanceStatus = Screening and assign ArchitectOwner. Do not advance if baseline capture failed.
9. Calculate the screening deadline from Business Calendar.
10. Create a Screening Review Task and a Jira-create Integration Job; notify the requester with RequestID and the tracking link.
11. Append SubmissionAccepted and BaselineCaptured events to Governance History.

**Completion check:** one submission creates one request/round, one baseline, and one screening task even when the trigger is delivered twice.

## 10. Build F02–F04 — screening, domain review, final decision

### F02 — approval task worker

**Trigger:** Review Tasks item created. This flow handles one task per run.

1. Claim the task only if it is Pending. Use a conditional update/ETag or equivalent atomic claim; a Get item followed by an unconditional Update item is not a lock.
2. Re-read the request; verify ReviewRound, BaselineID, task stage, reviewer identity, and current state.
3. Create the approval with the request ID, round, baseline link, assessment questions, due date, and permitted responses.
4. For the screening task, assign only the architect. Responses: Proceed, Rework, Reject. On Proceed, capture the architect's risk classification and required domains through a controlled architect flow/form, then read the approved Reviewer Matrix.
5. For each domain reviewer, create a separate unique Review Task. Suggested responses: Recommend approval; Recommend conditions; Rework; Reject. A domain response is advice to the authorized decision maker, not a final ARB decision.
6. For the final decision task, assign only the named chair/delegated decision authority. Responses: Approve; Approve with conditions; Rework; Reject. Custom responses are supported by Power Automate approvals. [Microsoft approval options](https://learn.microsoft.com/en-us/power-automate/create-approval-response-options)
7. Use **Create an approval** followed by **Wait for an approval** in the same bounded worker run if you need to save ApprovalID before waiting. Set a finite timeout below 30 days, for example 10 calendar days; keep business-day SLA calculation separate. Configure failure/timeout branches to mark TimedOut and escalate. Do not treat timeout as approval.
8. After a response, re-read the request and task before accepting it. If the round/baseline changed or the task is no longer active, record the response as stale and do not change the request.
9. Save response, authenticated responder, comments, timestamps, and ApprovalID; append history.

Do not set global approval-worker concurrency to 1 while waiting: one unanswered approval would block other requests. Use short atomic claims and unique task keys instead.

### F03 — stage coordinator

**Trigger:** Review Task response changes, or a frequent scheduled sweep of active requests. Prefer a scheduled sweep for the first pilot to simplify duplicate-event handling.

1. Read all tasks for the current RequestID and ReviewRound, with pagination.
2. If mandatory reviews are pending, remain in DomainReview.
3. If a mandatory reviewer reports a blocking risk, route to Rework or the charter's explicit risk-acceptance path. Never turn a majority vote into approval over an unresolved mandatory objection.
4. If reviewers propose conditions, create proposed Governance Actions with owner, due date, blocking gate, and acceptance criteria. Obtain any required exception acceptance separately.
5. Once all mandatory domain reviews are complete and blockers are resolved/accepted, create exactly one final decision task and set ARBDecision.
6. Use the Reviewer Matrix and captured boundary-system owners. Missing owners or unmatched rules create a routing exception for the architect; do not silently skip review.

Suggested routing from deck slide 7, to be ratified:

| Risk | Typical case | Participants |
|---|---|---|
| Low | Standard pattern, minor change | Architect plus applicable mandatory owners; delegated fast-track authority |
| Medium | New interface or extension | Architect plus relevant domain leads |
| High | Core deviation or critical integration | All affected mandatory leads plus ARB chair |
| Critical | Enterprise/regulatory exposure | ARB chair plus designated risk authority |

Pilot targets are screening 2 business days, domain review 3, final decision 5. Confirm whether these are stage targets or an overall target; this guide treats them as separate stage targets. Weekly or ad hoc delegated decisions are needed to meet a five-day final-decision target; a monthly-only board meeting cannot consistently meet it.

### F04 — decision recorder and ADR

**Trigger:** coordinator finds a valid final decision response for the current round.

1. Verify responder authority against the applicable charter/matrix. Check all required domain responses and accepted exceptions.
2. Build DecisionID from RequestID and round. Create the decision once with unique-value enforcement; use a short claim/conditional update to avoid concurrent recording.
3. For Approve with conditions, verify each condition has an owner, deadline, blocking gate, acceptance criteria, and explicitly permitted activity. If this information is absent, return the decision for completion.
4. Generate an ADR from a controlled HTML template using Compose → SharePoint Create file. Include context, options considered, standard-SAP assessment, Clean Core impact, integration pattern, risks, chosen design, rationale, baseline manifest, reviewer outcomes, decision maker/time, conditions, exceptions, and superseded decision.
5. Save the ADR in Architecture Decisions and link it to Decision Register and the request.
6. Apply outcome:

| Decision | State/action |
|---|---|
| Approve | Implementation; G1 controls recorded as passed with evidence |
| Approve with conditions | Implementation only for permitted activity; create actions; affected later gates remain blocked |
| Rework | Rework; notify requester to create a new linked submission; supersede active old-round tasks |
| Reject | Rejected; preserve rationale and decision record; prevent implementation authorization |

7. Create outbox jobs to synchronize Jira, create condition/remediation tasks, and add the ADR link.
8. Notify the requester and owners only after the decision/ADR records are complete. If ADR generation fails, do not present the request as fully approved.

A normal cloud-flow run has a 30-day maximum duration including pending approvals. Keep state in SharePoint and use bounded workers, scheduled reminders, and reissued task attempts with old tasks superseded; do not keep one flow waiting through the entire delivery lifecycle. [Microsoft flow limits](https://learn.microsoft.com/en-us/power-automate/limits-and-config)

## 11. Build F05 — Jira integration worker

**Trigger:** scheduled recurrence, for example every five minutes. Use sequential processing in the pilot because these are short integration operations, not human approvals.

1. Get Pending/RetryDue Integration Jobs using indexed filters; claim each with a lease/conditional update.
2. For CreateGovernanceIssue, create one Architecture Review issue and store the returned key immediately in both the job and request. Include an exact correlation label such as `sp-arb-000123` and RequestID in a dedicated custom field.
3. For CreateActionIssue, create/link a task for the Governance Action, Exception, or Technical Debt record. Persist the returned key against that entity before subsequent actions.
4. For updates, use the saved key; do not search by summary. Map custom fields using their actual environment-specific IDs.
5. Set governance mirrors and request links; apply the configured transition ID only when allowed by the Jira workflow.
6. If a create call returns an ambiguous timeout, mark UnknownOutcome. Do not blindly retry a non-idempotent create. Search by the correlation key after a delay and reconcile; if still uncertain, route to an operator before another create.
7. Mark successful jobs Done. On transient throttling/server failure, use bounded exponential retry and honor retry guidance; on permission/field validation failures, alert the owner for correction.
8. Write history and operational errors without credentials or sensitive document payloads.

Jira search can lag behind writes, so immediate “search then create” checks are not reliable duplicate prevention. An outbox, saved keys, leases, and unknown-outcome reconciliation reduce this risk; they do not make cross-platform writes transactional. [Microsoft Jira connector limitations](https://learn.microsoft.com/en-us/connectors/jira/)

### Field mapping

| SharePoint | Jira | Writer |
|---|---|---|
| RequestID | ARB Request ID + correlation label | SharePoint integration |
| Title/ProjectName | Summary and sanitized description | SharePoint integration |
| RiskRating | Risk Tier | SharePoint integration |
| ReviewRound/BaselineID | Review Round/Baseline ID | SharePoint integration |
| DecisionID/Outcome/ADRURL | Decision fields and ADR link | SharePoint integration |
| Action owner/due date | Assignee/due date | Initial assignment from SharePoint; later updates by agreed owner |
| Task status and delivery evidence | DeliveryStatus/EvidenceURL on linked action | Jira synchronization into SharePoint |

Do not use Jira priority as the sole store of architecture risk, or translate Jira Done directly into architecture compliance.

## 12. Build F06 — Jira progress back to SharePoint

For the pilot, use a scheduled flow that reads known linked Jira keys. This avoids relying on a generic modified-issue trigger being available or using a new-issue trigger for updates.

1. Every 15–30 minutes, read open linked Governance Actions and relevant delivery issues.
2. Fetch each Jira issue by its stored key. For larger volumes, implement bounded, paginated change queries with an overlap window and deduplicate by issue key plus updated timestamp.
3. Copy delivery-owned fields only: status, owner if agreed, completion date, and evidence references.
4. If Jira reports Done, set VerificationStatus = Pending and notify the appropriate architect/reviewer to accept the evidence.
5. An authorized verification flow checks the evidence and records Accepted/Rejected. A rejected verification reopens/remediates work through the agreed Jira workflow.
6. Do not change Decision Register, RiskApprover, or gate-pass fields from ordinary Jira updates.
7. Track successful synchronization times and reconcile open items daily. If field ownership is violated, alert instead of letting two systems overwrite each other repeatedly.

An event-driven webhook is a later option if lower latency is needed. It requires an approved authenticated receiver, event validation, replay protection, and the same field-ownership rules; it is not required for the pilot.

## 13. Build F07–F09 — gates, exceptions, and reminders

### F07 — compliance gates

Use a controlled **For a selected item** flow for a Gate Check, available only to authorized assessors, or create a Gate Review Task handled by F02. Validate the actual caller/approval responder and assigned role; a supplied Approver field is not proof. Assessors must provide evidence and an outcome.

| Gate | Required checks from the framework | Typical evidence |
|---|---|---|
| G1 Design | Standard SAP; Clean Core; API reuse; security; boundary impact | Baseline package, domain responses, ADR |
| G2 Development | Naming; reusable components; error handling; logging | Code-review record, ATC results where applicable, test results |
| G3 Integration | API/event design; retry; monitoring | Interface specification, error/retry tests, monitoring setup |
| G4 Deployment | Transport; rollback; monitoring readiness | Release/transport references, rollback rehearsal, runbook |

Create individual Gate Checks for each applicable control. For N/A, require architect approval and rationale. A gate passes only when each required control passes or has an explicitly accepted, unexpired exception permitted for that control; all actions blocking that gate must also have verified closure.

Before release clearance, re-read the current round, baseline, decision, conditions, exceptions, and gate results. A material design change invalidates clearance and triggers re-review. Record the release-manager verification in the pilot. SharePoint/Jira alone do not block an SAP transport.

### F08 — exception lifecycle

1. The requester/architect proposes an exception through a restricted input or selected-request flow.
2. Validate justification, affected standard/control, mitigation owner/plan, risk tier, approver, and sunset date.
3. Route risk acceptance to the designated authority, using the same identity, baseline, timeout, and audit checks as other approvals.
4. Once accepted, create remediation work in Jira through Integration Jobs.
5. Run a daily scan of accepted exceptions. Send 30/15/7-day reminders using the agreed local business date. Record a unique event key `ExceptionID|ExpiryDate|Threshold` for each reminder so retries do not spam owners. If a scan was missed, send the most urgent unsent applicable reminder.
6. On expiry, set Expired, notify the owner/chair/release manager, invalidate relevant future gate clearance, and escalate active exposure.
7. Renewal requires a fresh risk decision, mitigation review, and a new expiry; preserve the old acceptance record and link the successor.
8. Closure requires evidence verified by the designated authority. Jira completion alone does not close the exception.

Expiry does not automatically roll back already deployed SAP changes. That response follows the organization's operational risk process.

### F09 — business-day SLAs and escalation

1. Maintain Business Calendar for the pilot's agreed region and holiday policy.
2. Calculate a stage deadline by advancing through calendar dates and counting only IsWorkingDay = true. Define submission cutoff, time zone, due-time, paused/rework treatment, and business-day convention explicitly.
3. Do not use addDays(date, 3) to represent three business days.
4. Run a daily sweep of pending review tasks; remind before due date and escalate overdue tasks to the architect/chair/backup under the charter.
5. Keep overdue requests pending or in an explicit escalated state. Never approve on timeout or SLA breach.
6. Store reminder event keys and escalation timestamps. Do not repeatedly generate the same message every run.

### F10 — design change and re-review control

1. Trigger on Working Designs file-property/content changes for packages associated with active requests, or use an authorized architect's selected-request change-control flow. With the modified-file trigger, compare the observed file version against the captured manifest. Enable versioning; use **Get changes for an item or a file (properties only)** where applicable. [Microsoft SharePoint trigger guidance](https://learn.microsoft.com/en-us/sharepoint/dev/business-apps/power-automate/sharepoint-connector-actions-triggers)
2. Add `ChangeAssessmentStatus` (None/Pending/Material/NonMaterial) to Architecture Requests. Set Pending when a post-baseline change is detected and prevent new release clearance until the architect assesses it.
3. Record the affected files, change reason, assessor, and outcome in Governance History. A comment-only/nonmaterial change needs a documented assessment; do not silently replace the approved baseline.
4. For a material change, invalidate clearance, supersede outstanding review tasks, and return the request to Rework for a new submission/round. Update the Jira projection through an outbox job. Cancel obsolete approval objects where the supported action permits, and always ignore their later responses.
5. G4/release verification must require ChangeAssessmentStatus = None or a documented NonMaterial assessment, plus the current accepted round/baseline. In the pilot, the release manager rechecks this at release time because synchronization is asynchronous.

## 14. Add reporting, operational controls, and deployment checks

### Reporting

Start with SharePoint filtered views and Jira dashboards. Add Power BI when cross-list trend analysis is needed and sharing rights are confirmed.

| Metric | Definition/source |
|---|---|
| Review cycle time | SubmittedAt to final DecisionAt; publish whether elapsed or business days and how rework is counted |
| SLA attainment | Reviews completed by their defined stage deadline divided by completed reviews with applicable SLA |
| Decision distribution | Count distinct final DecisionIDs by outcome; distinguish rounds from requests |
| Open/overdue conditions | Governance Actions without accepted evidence, compared with DueDate |
| Exceptions | Accepted and unexpired; expired still requiring remediation; closed |
| Technical debt | Open linked Jira debt actions; report count/age and agreed effort measure separately |
| Clean Core compliance | Compliant applicable assessed items divided by applicable assessed items; define treatment of accepted deviations separately |
| API reuse | Reused interfaces divided by applicable new/changed interfaces under a published classification |
| RFC reduction | (Baseline RFC count − current RFC count) / baseline RFC count; report N/A if baseline is zero/missing |
| Interface success rate | Successful executions / total executions for a defined period from SAP integration monitoring |

Do not calculate SAP runtime health from SharePoint approval counts. Connect ATC, object inventories, and SAP Integration Suite/monitoring exports when those measures are in scope. Preserve source and observation dates. The supplied files contain no actual KPI values.

### Reliability and integrity

- For each flow, create Try/Catch scopes and configure run-after behavior for failure/timeout. Log RequestID, stage, job key, run URL, error category, and next action. [Microsoft error-handling guidance](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/error-handling)
- Use unique keys for ingestion, tasks, decisions, jobs, and reminders. Re-read authoritative state at every transition; use conditional writes or a short serialized coordinator for conflicting updates.
- Do not serialize long approval waits globally. Do not assume a Get/Update pair prevents races.
- If using the SharePoint connector's Send an HTTP request to SharePoint for conditional updates, use the item's current ETag with IF-MATCH; handle a precondition failure by re-reading state, not overwriting it unconditionally. Validate the exact endpoint and payload in DEV.
- Keep history in SharePoint under the retention policy; flow run history is an operational diagnostic, not the permanent governance record.
- Reconcile jobs, missing Jira keys, overdue approvals, orphaned tasks, and current decision/baseline mismatches daily.
- Confirm connector quotas, pagination, data volume, connection-token renewal, and restoration procedures during the pilot.

## 15. Test and roll out

Run UAT with business owners and administrators using separate requester, reviewer, chair, automation, and auditor accounts.

| Scenario | Expected result |
|---|---|
| Standard low-risk design | Correct delegated reviewers, versioned ADR, one Jira governance issue |
| New SAP-to-boundary-system interface | Integration, security, business/system owners routed according to rules |
| High/Critical deviation | Required chair/risk authority; no bypass via majority vote |
| Rework and resubmit | New round and baseline; old approval responses cannot approve it |
| Rejection | Rationale preserved; no implementation clearance |
| Conditional approval | Owned actions and explicit permitted activity; blocking gates remain blocked |
| Missing reviewer/owner | Routing error escalated; review not skipped |
| Approval timeout | TimedOut/escalated; no approval implied |
| Duplicate trigger or parallel submission | One accepted request/round, task set, and decision |
| Jira create succeeds but response is lost | UnknownOutcome reconciled; no blind duplicate create |
| Jira outage or throttling | Jobs retained/retried, owners alerted, no false synchronization success |
| Jira action marked Done | Evidence verification still required |
| Design changes after approval | Clearance invalidated and material change routed for re-review |
| Exception expires | Reminders/escalation and affected clearance invalidation; no automatic renewal |
| Requester edits via direct list/API | Restricted decisions/history cannot be changed |
| Jira user changes mirror field/calls release API | Cannot execute protected clearance transition or bypass release verification |
| Weekend/holiday/DST deadline | Matches the approved business calendar and time zone |
| Gate with failed control | Release verification fails until corrected or explicitly excepted |

### Illustrative pilot schedule

| Week | Work | Exit evidence |
|---|---|---|
| 1 | Charter, environments, access, portal, lists/libraries, Jira scheme | Approved model and working permissions |
| 2 | Submission, baseline capture, screening, reviewer routing, Jira outbox | One end-to-end low-risk review |
| 3 | Decision/ADR, rework, exceptions, gate checks, reminders | Conditional/rework/expiry scenarios pass |
| 4 | Reports, resilience/security UAT, training, support handover | Owner acceptance and documented pilot results |

This follows the deck's illustrative four-week MVP; it is not a committed estimate. Licensing, environment provisioning, custom Jira changes, regulated-process requirements, and automatic SAP release enforcement may extend delivery.

### Handover package

Keep the approved charter, data dictionary, permission matrix, flow inventory, Jira field/transition mapping, environment variables, test results, monitoring runbook, connection ownership, and recovery/reconciliation procedure together in the portal. Nominate owners for weekly intake/design review, monthly ARB/exception/boundary reviews, and quarterly Clean Core/integration/debt assessments.

## Supplied-source traceability

| Source | Requirements applied |
|---|---|
| SAP_ARB_Executive_Proposal (1).pptx, slides 3–6 | SAP principles, accountable domains, portal/automation architecture, lifecycle and decision branches |
| Same presentation, slides 7–8 | Proposed risk tiers/SLAs, G1–G4, exception reminders |
| Same presentation, slides 9–12 | Metrics, pilot plan, decision integrity, platform checks, release-control limits |
| SAP.Architecture.Governance.with.SharePoint.Steps (1).htm, phases 1–4 | Organization, architecture principles, boundary registry, libraries |
| Same HTML, phases 5–7 | Intake, checkpoints, repository structure |
| Same HTML, phases 8–10 | Metrics, sunset-dated exceptions, weekly/monthly/quarterly cadence |

The split between submissions and restricted master records, supporting lists, detailed flow mechanics, Jira schema, synchronization model, and test cases are proposed implementation details added by this guide.
