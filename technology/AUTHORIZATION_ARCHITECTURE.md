# Authorization Architecture Blueprint

## Purpose

This document describes a reusable authorization architecture for a
multi-tenant application with:

- personal, organization, and shared workspaces;
- hierarchical folders and folder-owned content;
- organization staff and subject/client assignments;
- personal or delegated relationships;
- product entitlements and feature limits;
- storage and usage quotas;
- reports, evidence, and historical records;
- live-update subscriptions;
- retention, cleanup, and legal-hold behavior; and
- web and native clients that should not reimplement policy.

The central design is **server-owned capability projection**. The server
evaluates authoritative relationships, resource scope, lifecycle, entitlement,
quota, and operation-specific rules. It then:

1. enforces the result on every read and mutation;
2. returns capabilities and allowed actions alongside projected data; and
3. lets clients render those capabilities without reconstructing role logic.

The examples are generic. Names, identifiers, limits, and policies should be
adapted to the product implementing the blueprint.

## 1. Executive model

Authorization is not one role comparison.

A useful decision has several independent inputs:

```text
decision =
  authenticated subject
  + resource ownership/scope
  + relationship grants
  + workspace/folder role
  + organization role
  + product entitlement
  + lifecycle constraints
  + quota/admission state
  + operation-specific policy
  + current transaction state
```

For example, a person may have:

- edit access to a folder;
- no entitlement to create a particular content type;
- permission to read an existing item;
- a full storage quota that blocks uploads;
- permission to archive but not hard-delete an item;
- subject access through an organization assignment; and
- retained access to a historical report after a current collaboration ends.

Flattening those facts into `role = editor` loses essential policy.

The recommended flow is:

```mermaid
flowchart LR
    A["Authenticate request"]
    C["Load actor context"]
    R["Resolve resource scope"]
    G["Load authoritative grants"]
    P["Evaluate operation policy"]
    Q["Evaluate limits and lifecycle"]
    D["Produce decision"]
    E["Enforce in transaction"]
    X["Project capabilities/actions"]

    A --> C --> R --> G --> P --> Q --> D
    D --> E
    D --> X
```

## 2. Goals and invariants

### 2.1 The server is authoritative

Every protected API route, background operation, download, live stream, and
mutation enforces authorization on the server. UI visibility is a convenience,
not a security boundary.

### 2.2 Roles are policy inputs, not client features

The client should ask:

- `canEdit`;
- `canMove`;
- `canInvite`;
- `canUpload`;
- `canViewHistory`; or
- “which actions did the server project?”

It should not normally ask:

```ts
const canEdit = user.isAdmin || folder.role === 'owner' || folder.role === 'edit'
```

That expression is incomplete as soon as entitlement, suspension, lifecycle,
subject access, quota, or a new authority basis is added.

### 2.3 Read, write, administration, and admission are separate

Do not collapse these questions:

1. May the actor see the resource?
2. May the actor change the resource?
3. May the actor manage other actors' grants?
4. May the system admit this consumption now?

The last question is where quotas and rate limits belong. A full quota does not
erase read access or folder membership.

### 2.4 Effective access is explainable

Every material decision should be attributable to:

- policy version;
- actor;
- resource;
- operation;
- authority basis;
- relevant grant or relationship;
- entitlement state;
- quota/lifecycle constraints; and
- allow/deny reason.

Clients may receive a safe subset of that explanation. Audit records may retain
more detail.

### 2.5 Revocation is timely

Removing a folder grant, organization assignment, personal relationship, or
entitlement must stop new unauthorized reads and writes quickly.

Long-lived tokens and caches must not turn a revoked relationship into hours of
continued access.

### 2.6 Historical evidence has explicit policy

Reports, submissions, audit events, and immutable evidence should not inherit
ordinary mutable-content behavior accidentally. Their visibility and retention
must be defined independently.

### 2.7 Cleanup authority is narrow

The system may need to delete expired objects after the initiating user's
ordinary access is gone. That is not a reason to grant the user indefinite
delete authority or give a worker unrestricted administrative access.

Retained cleanup operations use narrow server-owned claims, revalidate
protection rules, and record what happened.

## 3. Vocabulary

### 3.1 Actor

The authenticated account, service identity, or background operation attempting
an action.

### 3.2 Subject

The person or entity the data is about. An actor may be their own subject or
may act for another subject through a current relationship.

### 3.3 Resource

The object being read or mutated: workspace, folder, document, form, report,
asset, schedule item, membership, or operation job.

### 3.4 Scope

The authorization boundary containing the resource, often a folder, workspace
root, organization, subject, or owner account.

### 3.5 Grant

An authoritative record assigning access, such as folder membership,
organization membership, subject assignment, or delegated relationship.

### 3.6 Entitlement

A product or plan capability. Entitlements answer whether an otherwise
authorized actor can exercise a class of product features.

### 3.7 Capability

A server-derived boolean or structured permission for a concrete action in a
specific context.

### 3.8 Admission decision

A limit check performed immediately before consumption, such as storage bytes,
monthly credits, concurrent jobs, or item count.

### 3.9 Authority basis

The safe explanation of why a resource is visible, such as:

- owner;
- explicit folder grant;
- inherited folder grant;
- organization staff;
- delegated personal relationship; or
- retained historical access.

### 3.10 Lifecycle

The resource state that changes allowed operations: active, archived, pending,
processing, failed, expired, retained, or purged.

## 4. Separate the policy planes

A mature system benefits from distinct policy planes.

| Plane | Examples | Question answered |
| --- | --- | --- |
| Authentication | session, token, device | Who is acting? |
| Global administration | platform operator scopes | Which control-plane APIs are available? |
| Workspace/content | root and folder grants | Which content is visible/editable? |
| Organization | owner, manager, staff, member | Which organization operations are available? |
| Personal relationship | self, guardian, care-team, delegate | Which subject data is visible/actionable? |
| Entitlement | plan capabilities | Which product features may be exercised? |
| Quota | bytes, credits, count, concurrency | May this consumption be admitted now? |
| Lifecycle | active, archived, retained | Is this operation valid for the current state? |
| Retention/cleanup | epoch, hold, cleanup claim | May the server remove expired material? |

These planes combine at an operation boundary but should remain independently
modeled and testable.

### 4.1 Why not one universal role?

A universal hierarchy such as:

```text
admin > owner > manager > editor > viewer
```

fails because:

- organization manager does not imply folder editor;
- folder owner does not imply subject-record access;
- subject delegate does not imply organization administration;
- global admin may be intentionally excluded from ordinary private content;
- an editor without an authoring entitlement may be read-only;
- a viewer may retain report access after losing folder access; and
- cleanup workers require delete authority without interactive read authority.

Use typed relationships and operation policies instead.

## 5. Authoritative data model

The exact schema varies, but the following records form a strong base.

### 5.1 Accounts and sessions

```text
account
auth_session
account_role
account_entitlement_revision
```

Account roles should be reserved for platform control-plane functions. Product
data access should come from domain grants.

### 5.2 Workspace roots and folders

```text
workspace_root
folder
folder_member
```

Suggested folder membership fields:

```text
account_id
folder_id
effective_role
explicit_role nullable
authority_basis
dirty
created_at
updated_at
```

`explicit_role` records a direct grant. `effective_role` is a materialized
projection after inheritance and organization eligibility. `dirty` indicates
the projection requires recalculation.

### 5.3 Organizations

```text
organization
organization_member
organization_subject_assignment
organization_workspace_root
```

Keep staff eligibility separate from role. An organization membership may
exist but be suspended because a required entitlement is missing.

### 5.4 Personal and delegated relationships

Possible relationship records include:

```text
account_subject_identity
subject_guardian
subject_delegate
care_team_membership
contact_relationship
```

Do not assume that a social/contact relationship grants private-data access.
Each relationship kind has an explicit capability contract.

### 5.5 Resources

Folder-owned mutable content stores `folder_id` as its permission boundary:

```text
document
form
template
file
asset_reference
```

Subject-owned or evidentiary records may instead store:

```text
subject_id
created_by_account_id
source_workspace_root_id
source_folder_id
organization_id nullable
```

These references support later authorization without relying on mutable names
or client-supplied context.

### 5.6 Quotas

```text
workspace_usage_projection
workspace_quota_policy
usage_reservation
usage_ledger
```

Usage projection is a performance view. The authoritative source remains
resource metadata plus reservations/ledger entries.

### 5.7 Retention and cleanup

```text
retention_epoch
retention_hold
cleanup_job
cleanup_item
cleanup_audit
```

Retention epochs are append-only lifecycle evidence. Cleanup jobs carry narrow
scope, not a copy of an interactive user's entire authorization context.

## 6. Capability vocabulary

### 6.1 Prefer operation-shaped capabilities

Capabilities should describe user-visible or API-visible operations:

```ts
type FolderCapabilities = {
  canRead: boolean
  canCreateChildFolder: boolean
  canCreateContent: boolean
  canUpload: boolean
  canRename: boolean
  canMove: boolean
  canArchive: boolean
  canDelete: boolean
  canManageMembers: boolean
  canInvite: boolean
}
```

Avoid overly broad values such as `canManage` unless the API contract defines
exactly what “manage” includes.

### 6.2 Structured capability results

For complex actions, return more than a boolean:

```ts
type Capability = {
  allowed: boolean
  reason?: string
  basis?: 'owner' | 'folder_grant' | 'organization_staff' | 'delegate'
  constraints?: {
    maxBytes?: number
    remainingBytes?: number
    requiresConfirmation?: boolean
  }
}
```

Use stable machine-readable reason codes. Human messages can be localized in
the client or returned separately.

### 6.3 Action projections

For collections, the server can project ready-to-render actions:

```json
{
  "id": "resource_123",
  "name": "Example",
  "actions": [
    { "kind": "open", "href": "/items/resource_123" },
    { "kind": "edit", "href": "/items/resource_123/edit" },
    { "kind": "archive", "method": "POST" }
  ]
}
```

This prevents every tile, table, mobile menu, and command palette from
recreating policy.

Action projections do not replace server checks. A mutation re-evaluates
authorization.

## 7. Evaluation pipeline

Define one policy pipeline for route handlers and service operations.

### 7.1 Authenticate

Resolve:

- account ID;
- session/device ID;
- platform control-plane scopes;
- current entitlement summary;
- current organization membership summaries; and
- security state such as suspension.

Treat session claims as hints where relationships may have changed since token
issuance. Load current state for sensitive decisions.

### 7.2 Resolve the canonical resource

Load the resource by identifier and derive its true scope from the database.
Never accept `folderId`, `organizationId`, or `subjectId` from the request as
proof that a resource belongs there.

### 7.3 Load relevant grants

Load only policy inputs needed for the operation:

- effective folder membership;
- organization membership and eligibility;
- subject relationship;
- resource creator/owner;
- report/submission provenance;
- lifecycle state;
- entitlement; and
- quota state.

### 7.4 Evaluate policy

A policy function should be pure where possible:

```ts
type Decision = {
  allowed: boolean
  code: string
  basis?: string
  policyVersion: string
}

function canEditContent(input: EditContentPolicyInput): Decision {
  if (!input.resource.active) return deny('resource_not_active')
  if (!input.folder.canEdit) return deny('folder_edit_required')
  if (!input.entitlements.canAuthor) return deny('authoring_entitlement_required')
  return allow('folder_editor_with_authoring', input.folder.basis)
}
```

### 7.5 Enforce

For a read:

- filter at query time when possible;
- verify the loaded resource remains in authorized scope; and
- redact fields that require stronger capabilities.

For a mutation:

- begin a transaction;
- lock or share-lock relevant grant/resource rows;
- re-evaluate current state;
- perform quota reservation if needed;
- write resource and audit rows atomically; and
- commit.

### 7.6 Project

Return:

- resource data permitted by the decision;
- effective capabilities;
- actions;
- safe authority basis;
- relevant quota summary; and
- a concurrency token where stale client writes matter.

## 8. Hierarchical folder permissions

Folders are both navigation and permission boundaries. A robust hierarchy
supports direct grants, inheritance, moves, shares, and auditable repair.

### 8.1 Role lattice

A simple folder role lattice is:

```text
owner > edit > view > none
```

Define the meaning precisely:

| Role | Read | Create/edit content | Move/delete content | Manage folder grants |
| --- | --- | --- | --- | --- |
| owner | yes | entitlement-dependent | yes | yes |
| edit | yes | entitlement-dependent | yes | normally no |
| view | yes | no | no | no |
| none | no | no | no | no |

Creation remains entitlement-dependent. Role alone is not a product license.

### 8.2 Direct versus effective roles

For each account/folder pair:

- `explicit_role` is the grant set directly on that folder;
- inherited candidates come from visible ancestors or root authority;
- `effective_role` is the strongest applicable candidate after eligibility
  rules; and
- `authority_basis` explains the winning source.

Keep direct grants after recalculation. Rebuild inherited materializations from
authoritative direct grants.

### 8.3 Inheritance algorithm

A deterministic recalculation can:

1. load all folders in parent/order sequence;
2. load direct grants;
3. load root grants derived from organization or delegated authority;
4. traverse roots to descendants;
5. combine the direct candidate and inherited parent candidate;
6. apply eligibility filters;
7. choose the strongest effective role;
8. upsert materialized rows; and
9. remove obsolete inherited-only rows.

Pseudo-code:

```ts
for (const folder of foldersInParentOrder) {
  for (const account of relevantAccounts(folder)) {
    const explicit = directGrant(folder.id, account.id)
    const inherited = effectiveGrant(folder.parentId, account.id)
    const authority = rootAuthority(folder, account.id)
    const winner = strongestEligible([explicit, inherited, authority])
    materialize(folder.id, account.id, winner)
  }
}
```

### 8.4 Eligibility filters

An inherited organization-root grant may be valid only while:

- organization membership remains active;
- its role remains eligible;
- any required product entitlement remains active; and
- the organization/subject assignment remains current.

Apply those filters in the authoritative permission query as well as the
materializer. This provides defense while repair is pending.

### 8.5 Dirty rows and recalculation

Mutating a direct grant, moving a folder, changing root authority, or changing
an eligibility source marks affected rows/subtrees dirty.

The route can:

1. perform the authoritative mutation;
2. recalculate affected descendants in the same transaction when tractable;
3. return affected folder IDs; and
4. refresh the visible workspace slice.

For very large trees, use a queued repair with conservative query-time checks.
Do not temporarily over-grant while waiting.

### 8.6 Moves

Moving a folder changes inherited access for its entire subtree. A safe move:

- locks the source, destination, and affected subtree;
- requires move authority on the source;
- requires create/receive authority on the destination;
- prevents cycles;
- checks workspace-root compatibility;
- updates parent/order;
- recalculates effective memberships; and
- audits lost and gained access counts.

Never let the client update `parent_id` directly.

### 8.7 Permission audit and repair

Provide a server-owned audit that compares:

- expected inherited rows;
- actual inherited rows;
- missing rows;
- extra rows;
- role mismatches;
- dirty rows; and
- content whose visible folder boundary is inconsistent.

The audit response should redact member information unless the actor may manage
the folder.

A repair endpoint:

1. requires grant-management authority;
2. recalculates from direct grants;
3. returns the post-repair audit;
4. returns updated member and folder projections; and
5. emits a repair audit event.

### 8.8 Hidden ancestors

A user may receive a direct share to a nested folder without access to every
ancestor. The workspace projection should:

- treat the highest visible folder as a root in that user's view;
- avoid exposing hidden ancestor names;
- build breadcrumbs only from visible nodes; and
- avoid inferring inaccessible siblings from ordering or counts.

## 9. Workspace-root projections

Workspace roots are a server-owned navigation and policy projection, not a
second permission store.

### 9.1 Root kinds

A useful contract is:

```ts
type WorkspaceRoot = {
  id: string
  kind: 'personal' | 'organization' | 'shared'
  label: string
  rootFolderIds: string[]
  role: 'owner' | 'edit' | 'view'
  authorityBasis:
    | 'owner'
    | 'folder_grant'
    | 'organization_staff'
    | 'delegate'
  authoringState: 'writable' | 'read_only'
}
```

This tells the client how to group accessible folders without asking it to
interpret organization or relationship rows.

### 9.2 Personal roots

A personal root is normally:

- owned by the account;
- shown as one personal workspace;
- writable only when the relevant entitlement is active; and
- optionally annotated with retention state after entitlement loss.

The root remains recognizable even when authoring becomes read-only or its
content enters retention.

### 9.3 Organization roots

An organization root is projected only when current organization access and
folder eligibility allow it.

Its safe metadata may include:

- organization ID;
- display label;
- logo read capability;
- effective folder role;
- management capabilities; and
- suspension/read-only explanation.

### 9.4 Shared roots

Top-level visible folders that are neither owned nor organization roots are
grouped as shared workspaces. Grouping may use:

- source organization;
- owner account;
- delegated subject; or
- the visible root itself.

When multiple visible roots share one source, choose:

- strongest role for the group;
- writable if any included root is writable;
- most explanatory authority basis; and
- stable ordering.

Grouping must never expose inaccessible source metadata.

### 9.5 Root projection versus authorization

The root list is a convenient result of authorization, not authorization
itself. API routes still check the concrete folder/resource.

## 10. Organization capabilities

### 10.1 Roles and flags

Organizations commonly need:

- owner;
- staff;
- manager staff; and
- ordinary member/client.

Manager may be a flag on staff rather than a separate public role. This avoids
turning a historical schema choice into every client contract.

### 10.2 Current access state

Project a scoped result:

```ts
type OrganizationAccess = {
  organizationId: string
  accountId: string
  role?: 'owner' | 'staff' | 'member'
  isOwner: boolean
  isStaff: boolean
  isManager: boolean
  accessState: 'active' | 'suspended'
  suspensionReason?: string
}
```

This separates membership from its exercisability. A staff record may remain
for history while product entitlement suspension blocks staff functions.

### 10.3 Management operations

Define operation-specific helpers:

- require organization read;
- require active staff;
- require manager staff;
- require owner;
- require capability to invite a requested role;
- require capability to manage a subject assignment; and
- require capability to manage billing or destructive settings.

Do not make `isStaff` automatically authorize owner-only actions.

### 10.4 Organization membership does not replace folder grants

Organization role defines organization administration and may seed root folder
access. Content routes still resolve effective folder membership.

This keeps behavior correct when:

- an organization has several roots;
- a staff member is restricted to one subtree;
- a root is shared outside the organization;
- organization access is suspended;
- a folder moves; or
- content is copied into personal space.

### 10.5 License-gated staff access

If staff functionality requires a paid entitlement:

- retain the membership record;
- project `accessState = suspended`;
- remove or disable folder eligibility immediately;
- return a distinct entitlement-required error;
- restore access when entitlement becomes effective; and
- audit suspension/restoration.

A missing entitlement is not the same as “not a member.”

### 10.6 Subject assignments

An organization may assign subjects/clients independently from organization
membership. Subject access requires:

1. current eligible staff access to the organization; and
2. a current assignment or a policy granting all-subject access.

Leaving the organization revokes future subject access. Historical data policy
is evaluated separately.

## 11. Personal relationships

### 11.1 Relationship types have explicit contracts

Examples:

| Relationship | Possible capabilities |
| --- | --- |
| self | full personal read/write subject to lifecycle |
| guardian/delegate | subject read, schedule, or authoring according to grant |
| care-team member | selected operational access |
| contact | directory visibility only |
| invite pending | no protected-data access |

Never infer protected-data access from “knows this person.”

### 11.2 Active-at-time checks

Relationship rows should support:

- effective start;
- optional end/revocation;
- status;
- granted capability set or role;
- issuer;
- subject;
- delegate; and
- audit metadata.

Queries should evaluate whether the relationship is active at the decision
time. Historical reports may use a different rule than current profile access.

### 11.3 Personal-folder delegation

A delegated relationship can synthesize a folder candidate, such as edit or
view access to a subject's personal root.

Prefer direct folder membership when it exists. Use delegated authority as a
fallback and record its basis. This avoids a lower synthetic grant overriding a
carefully assigned direct role.

### 11.4 Revocation and descendants

When a delegated relationship ends:

- remove its root authority;
- recalculate descendant effective folder rows;
- revoke live tokens or allow only a very short expiry;
- invalidate authorization caches;
- stop new subject reads/writes;
- preserve audit evidence; and
- evaluate report retention separately.

## 12. Combining authorities

### 12.1 Union for visibility, intersection for action

A resource may be visible through more than one basis. Read visibility is often
the union of valid paths:

```text
can read =
  owner
  OR folder grant
  OR subject relationship
  OR organization subject assignment
  OR retained evidence policy
```

A mutation normally requires an intersection:

```text
can mutate =
  resource authority
  AND operation entitlement
  AND valid lifecycle
  AND subject authority when applicable
  AND quota admission when consuming
```

### 12.2 Choose a primary explanation

When several paths allow access, return one stable authority basis for display
and audit summaries, while retaining the full evaluated set internally.

Suggested precedence favors the most direct:

1. owner/self;
2. explicit resource/folder grant;
3. inherited grant;
4. delegated relationship;
5. organization assignment;
6. retained historical policy.

Precedence is explanatory, not necessarily a permission-strength hierarchy.

### 12.3 Deny rules

Explicit deny rules are harder to reason about than positive grants and should
be rare. If supported, define whether deny:

- overrides all grants;
- applies only within one authority plane;
- has start/end times; and
- propagates to descendants.

For many products, removing a positive grant is simpler than adding deny.

## 13. Resource policy patterns

### 13.1 Folder-owned mutable content

Typical policy:

| Operation | Folder requirement | Other requirements |
| --- | --- | --- |
| read/open | view or stronger | resource visible lifecycle |
| play/use | view or stronger | usage entitlement if required |
| edit | edit or owner | authoring entitlement; active resource |
| rename | edit or owner | active resource |
| move | edit/owner source and destination | compatible roots; no blocked dependencies |
| archive | edit or owner | lifecycle transition allowed |
| hard delete | edit or owner | dependency preview permits it |
| share | owner | grant-management policy |

### 13.2 Assets

Knowing an asset ID is never authority. Asset reads should derive access from:

- owning resource;
- explicit reusable-asset grant;
- report/evidence relationship;
- public catalog state; or
- short-lived server-issued read capability.

Uploads require both:

- permission to attach the future asset to its target scope; and
- quota reservation.

### 13.3 Schedules and assignments

Scheduling may require:

- read/use permission for the content;
- authority over the target subject;
- scheduling capability;
- valid subject/organization relationship;
- active lifecycle; and
- optional quota or plan allowance.

Do not equate content edit access with subject scheduling access.

### 13.4 Copy and deep graph operations

Deep copy is server-owned because it must:

- read the complete source graph;
- verify destination create authority;
- check asset reuse/copy rules;
- remap identifiers and references;
- omit inaccessible bindings;
- enforce quota;
- audit the operation; and
- roll back atomically on failure.

The result should report copied, omitted, and blocked elements without exposing
inaccessible source details.

## 14. Reports and historical evidence

Reports, submissions, events, answers, exports, and signatures are historical
evidence. They need purpose-built access rules.

### 14.1 Provenance fields

Store enough immutable provenance to evaluate access later:

- submitting/creating account;
- subject;
- source resource and workspace;
- source organization where applicable;
- session or submission ID;
- created timestamp;
- snapshot labels;
- report source kind; and
- evidence asset links.

Do not rely solely on the current location of a source document.

### 14.2 Visibility paths

A report may be visible to:

- the submitter;
- the subject/self account;
- current authorized delegates;
- current authorized organization staff;
- owners/editors of the source form or content, if product policy permits;
- an explicit report recipient; or
- platform operators with a narrowly audited support capability.

Define whether access survives later revocation. Common choices:

- current-relationship-only for live profile views;
- retained access for a report created while the relationship was active;
- submitter and subject always retain access; or
- organization retains evidence produced in its workflow.

There is no universally correct choice. Encode the selected rule directly.

### 14.3 Combined-source evidence

When one report combines several sources, visibility is not necessarily the
intersection of all source permissions. Define the report as its own resource
with captured provenance and explicit access paths.

Otherwise a later edit to one source folder can make historical evidence
unexpectedly disappear.

### 14.4 Evidence asset reads

Evidence asset authorization follows the report/answer, not merely the source
folder. The server:

1. verifies report or answer visibility;
2. verifies the asset is linked as evidence;
3. issues a bounded read response or signed URL; and
4. audits sensitive access when required.

### 14.5 Exports

Creating an export requires report visibility plus export capability. Reading a
completed artifact requires:

- current authorization for the export job or report;
- artifact readiness;
- non-expired retention state; and
- a fresh signed read capability.

An old download URL should not grant perpetual access.

## 15. Product entitlements

### 15.1 Capabilities, not tier checks

Convert plan/tier state into a capability summary:

```ts
type ProductCapabilities = {
  canCreateFolders: boolean
  canCreateDocuments: boolean
  canAuthor: boolean
  canUpload: boolean
  canUseOrganizations: boolean
  canRunReports: boolean
}
```

Domain services consume these booleans. They should not compare plan names.

This allows:

- grandfathered accounts;
- trials;
- promotional grants;
- enterprise overrides;
- feature flags; and
- future plan renaming

without rewriting every policy.

### 15.2 Effective entitlement state

An entitlement projection should include:

- source revision ID;
- effective plan;
- active/effective boolean;
- issued, expiration, revocation, and supersession times;
- capability summary;
- numeric allowances; and
- safe reason when inactive.

Treat revisions as append-only history. One current pointer or deterministic
latest-effective query identifies the active state.

### 15.3 Role and entitlement intersection

Examples:

| Folder role | Author entitlement | Result |
| --- | --- | --- |
| edit | yes | may edit active content |
| edit | no | read-only despite folder role |
| view | yes | read-only despite entitlement |
| owner | no | may manage ownership/retention according to policy, but not author |

The UI should receive `authoringState` or `canEdit` directly rather than
reconstructing this table.

### 15.4 Entitlement loss

Entitlement loss may:

- stop creating new content;
- make existing personal workspaces read-only;
- suspend organization staff privileges;
- start a retention epoch;
- preserve playback/read access;
- preserve historical reports; and
- leave ownership records intact.

Do not delete content synchronously during the request that changes the
entitlement.

## 16. Quotas and admission control

Quota is related to authorization but should not be represented as a role.

### 16.1 Policy and usage

A quota decision combines:

```text
allowance
- committed usage
- active reservations
- safety margin
= available capacity
```

Allowance may come from:

- account entitlement;
- organization base allowance;
- counts of eligible members or assigned subjects;
- purchased add-ons; and
- temporary administrative grants.

### 16.2 Workspace quota projection

Return a safe summary:

```ts
type QuotaSummary = {
  state: 'ready' | 'pending' | 'unavailable' | 'not_configured'
  limitBytes?: number
  usedBytes?: number
  reservedBytes?: number
  remainingBytes?: number
  updatedAt?: string
}
```

The UI can warn or disable known-impossible actions. The server still performs
the admission check.

### 16.3 Reserve before upload

For a direct object upload:

1. authorize target attachment;
2. validate declared content type and size;
3. lock the workspace usage row;
4. calculate committed usage plus live reservations;
5. create a bounded reservation;
6. issue the upload contract;
7. verify actual object metadata on completion;
8. convert reservation to committed usage; and
9. release or expire abandoned reservations.

This prevents concurrent uploads from each seeing the same remaining space.

### 16.4 Unknown usage

If usage projection is pending or stale:

- low-risk reads continue;
- destructive cleanup may continue when it reduces usage;
- new consumption can be temporarily blocked or admitted under a conservative
  bound;
- the UI receives a distinct “usage calculating” state; and
- a projection worker reconciles authoritative bytes.

Do not interpret missing usage as zero.

### 16.5 Organization-derived allowances

If an organization allowance depends on membership counts:

- count only eligible active staff;
- track suspended staff separately;
- count active subject/client assignments according to policy;
- compute the allowance server-side;
- recalculate when membership/assignment/entitlement changes; and
- audit overrides.

The count is an entitlement input, not authorization to see those accounts.

### 16.6 Cleanup under full quota

Users must be able to archive/delete material or abandon uploads when full.
Quota policy should block net-new consumption, not recovery operations.

## 17. Retention architecture

Retention is a lifecycle policy layered over ownership and entitlement.

### 17.1 Retention epochs

When an effective entitlement is lost, create a retention epoch:

```ts
type RetentionEpoch = {
  id: string
  ownerAccountId: string
  rootId: string
  triggerRevisionId: string
  triggerKind: 'expired' | 'revoked' | 'replaced'
  startedAt: string
  eligibleAt: string
  state: 'pending' | 'processing' | 'failed' | 'canceled' | 'purged'
}
```

Use calendar policy deliberately. “Twelve months” and “365 days” are not always
the same.

### 17.2 Reconciliation

The system should reconcile epochs when:

- entitlement is lost;
- entitlement is restored;
- current entitlement pointers change;
- account lifecycle changes;
- root ownership changes; or
- a worker finds inconsistent state.

Restoring an effective entitlement cancels active epochs. Replacing one active
paid entitlement with another should not start retention.

### 17.3 Read-only period

During retention, the workspace projection can remain visible with:

- read-only authoring state;
- purge eligibility time;
- pending/processing/failed status; and
- upgrade/export/cleanup actions permitted by policy.

The client does not infer this from plan names.

### 17.4 Claiming retention work

A worker claims due epochs transactionally:

- select one due row;
- use `FOR UPDATE SKIP LOCKED`;
- mark it processing;
- record lease owner and expiry;
- increment attempt count; and
- commit quickly.

The purge itself occurs in a separate bounded transaction after revalidation.

### 17.5 Revalidate before purge

Before deletion:

1. lock the epoch;
2. verify it is still processing and the lease is valid;
3. reload current account/entitlement state;
4. cancel if entitlement was restored;
5. verify the root is still a personal root owned by the expected account;
6. check retention holds;
7. calculate the exact purge scope;
8. purge in dependency order;
9. preserve required identity, billing, membership, and audit records;
10. record a redacted result; and
11. mark the epoch purged.

The old entitlement-loss event is not enough authority to delete current data.

### 17.6 Retry behavior

On failure:

- clear the lease;
- record a bounded error message;
- schedule exponential backoff;
- retain attempt count;
- move to failed after a maximum;
- expose an operations review capability; and
- never silently mark partial work successful.

Purge operations should be idempotent or resume from explicit item state.

## 18. Retained cleanup authority

Ordinary access often disappears before cleanup becomes due. Model cleanup as
a separate server capability.

### 18.1 Cleanup claim

A cleanup claim should identify:

- operation kind;
- exact root/resource/artifact;
- policy version;
- reason and retention deadline;
- claimant service identity;
- lease and expiry;
- dry-run/apply mode;
- expected protection state; and
- audit correlation ID.

It should not contain a reusable interactive bearer token.

### 18.2 Narrow allowed operations

A cleanup worker may be allowed to:

- list candidates in one bounded scope;
- read metadata required to classify them;
- delete eligible object bytes;
- archive or delete eligible database rows;
- update cleanup job state; and
- append audit events.

It should not be allowed to:

- browse unrelated user content;
- create new content;
- change memberships;
- bypass retention holds;
- impersonate a user; or
- issue arbitrary download URLs.

### 18.3 Candidate classification

Every candidate should become one of:

- eligible;
- too new;
- currently referenced;
- protected by hold;
- active/pending;
- already deleted;
- metadata inconsistent;
- outside scope; or
- requires manual review.

Return aggregate results and safe identifiers. Do not delete “anything older
than N days” without reference and lifecycle checks.

### 18.4 Dry run and apply

Operational cleanup endpoints should support:

- dry run by default;
- bounded batch size;
- stable cutoff time captured at job creation;
- apply requiring stronger capability and confirmation;
- idempotency key;
- per-item outcomes; and
- redacted audit summary.

Dry run and apply must share the same classifier to avoid policy drift.

### 18.5 Retention holds

A hold should:

- identify protected scope;
- include reason, issuer, and timestamps;
- be visible only to authorized operators;
- block physical deletion;
- not necessarily restore ordinary interactive access; and
- be checked immediately before every destructive action.

### 18.6 Object storage cleanup

Deleting database rows and object bytes is a distributed operation. Use
explicit state:

1. classify database candidate;
2. mark deletion intent or create cleanup item;
3. delete object using server-owned storage credentials;
4. record provider result;
5. delete/archive metadata when safe; and
6. retry failures without losing evidence.

Never let a stale presigned URL serve as cleanup authority.

## 19. Live subscriptions and delegated read tokens

Live updates need the same authorization rigor as HTTP reads.

### 19.1 Server-issued live capability

A live token should contain:

- actor/subject ID;
- exact resource scope;
- explicit read permission names;
- filter bounds;
- issued and expiry times;
- policy contract version; and
- token identifier.

Examples of permission names:

```text
read:folder
read:folder-content
read:report-detail
read:report-evidence
read:schedule-range
read:asset-status
```

Avoid `read:everything`.

### 19.2 Scope every token

Depending on the stream, bind:

- folder ID;
- document ID and folder ID;
- report ID and optional session ID;
- time-range bounds;
- asset ID allowlist;
- inbox filter values; or
- operation class.

The live broker should not trust filters supplied after token issuance unless
they are a subset of the signed bounds.

### 19.3 Contract versions

Include a permission-contract version. When the tables, projections, or policy
scope change, increment the version so stale token handling is explicit.

### 19.4 Revocation strategy

Combine:

- short token TTL;
- current-session validation;
- server-side token revocation for high-risk streams;
- connection termination on membership changes where practical; and
- permission re-evaluation before issuing refresh tokens.

A live token is a temporary delegated capability, not permanent proof of a
relationship.

### 19.5 Table allowlists

If a broker can read database change feeds, each live contract should declare:

- permitted tables;
- permitted projected fields;
- predicate builder;
- resource scope;
- permission names; and
- sanitization rules.

The client never receives raw database change events.

## 20. Client architecture

### 20.1 Render projections, do not derive policy

The client consumes:

- workspace roots;
- effective folder role and authority basis;
- resource capabilities;
- action arrays;
- organization management capabilities;
- subject-access summaries;
- quota state;
- lifecycle state; and
- denial reason codes.

Components should receive operation-shaped props:

```tsx
<ItemMenu
  actions={item.actions}
  onAction={handleAction}
/>
```

rather than user/session objects from which they derive policy.

### 20.2 Centralize presentation helpers

Some client derivation is appropriate:

- whether an action is currently busy;
- whether a form is locally valid;
- whether the viewport can display an action inline;
- translating a server reason code;
- combining server capability with unsaved UI state; and
- hiding an unavailable action versus showing it disabled.

These are presentation decisions, not authority.

### 20.3 Hooks expose capabilities

A route controller can expose:

```ts
type EditorAuthorization = {
  canEdit: boolean
  canShare: boolean
  canArchive: boolean
  readOnlyReason?: string
}
```

Nested editor components do not independently inspect account role,
organization membership, or plan tier.

### 20.4 Avoid stale optimistic assumptions

If a capability disappears:

- stop optimistic writes;
- preserve unsaved client state where safe;
- refetch the resource projection;
- show the server reason;
- do not retry an unauthorized mutation automatically; and
- close live subscriptions that can no longer refresh.

### 20.5 Routes are not proof

Client route guards improve navigation but do not authorize. A deep link can
always call the API directly.

### 20.6 Server-projected action IDs

Use stable action kinds, not labels:

```ts
type ActionKind =
  | 'open'
  | 'edit'
  | 'move'
  | 'archive'
  | 'delete'
  | 'download'
  | 'manage_members'
```

Labels, icons, and menu placement remain client presentation. The server may
include a route or operation descriptor, but never arbitrary executable code.

## 21. Server enforcement patterns

### 21.1 Route-service-policy separation

A clean request path is:

```text
route
  -> parse and authenticate
  -> service operation
      -> repository loads
      -> policy decision
      -> transaction mutation
      -> audit
      -> response projection
```

Routes should not contain repeated role expressions. Services invoke named
policy helpers.

### 21.2 Require helpers

Provide helpers at meaningful boundaries:

```ts
requireFolderRead(actor, folderId)
requireFolderEdit(actor, folderId)
requireFolderGrantManagement(actor, folderId)
requireOrganizationStaff(actor, organizationId)
requireOrganizationManager(actor, organizationId)
requireSubjectRead(actor, subjectId)
requireSubjectWrite(actor, subjectId)
requireReportRead(actor, reportId)
requireStorageAdmission(actor, workspaceId, bytes)
```

Each returns a typed context that later code can use without reloading the same
inputs.

### 21.3 Context objects

Example:

```ts
type AuthorizedFolderContext = {
  actorId: string
  folderId: string
  role: 'owner' | 'edit' | 'view'
  basis: string
  authoringState: 'writable' | 'read_only'
  capabilities: FolderCapabilities
}
```

Do not return raw membership rows when a normalized policy context is safer.

### 21.4 Transaction-time enforcement

A preflight check outside a transaction is useful for early feedback but not
sufficient for mutation. Relationships can change between check and write.

Inside the transaction:

- reload or lock the resource;
- load/lock relevant grant rows;
- validate lifecycle;
- verify destination scope;
- reserve quota;
- perform the mutation; and
- append audit evidence.

Use `FOR SHARE` for rows that must remain stable but are not mutated, and
`FOR UPDATE` for state transitions.

### 21.5 Authorization in SQL

For list reads, encode authorization in query predicates rather than:

1. selecting all rows; and
2. filtering them in application memory.

Benefits:

- prevents accidental leaks through pagination/counts;
- improves performance;
- keeps database snapshot consistency; and
- avoids loading sensitive fields.

Policy helper SQL fragments should remain centralized and tested. Avoid
copy-pasting a complicated predicate across repositories.

### 21.6 Mutation predicates

Whenever possible, include expected state in the mutation:

```sql
UPDATE resource
SET lifecycle = 'archived', updated_at = clock_timestamp()
WHERE id = $1
  AND lifecycle = 'active'
RETURNING id;
```

Then treat zero rows as a conflict or state-policy denial. The authorization
context still comes from server evaluation.

### 21.7 Batch operations

For batch mutations:

- authorize each distinct scope once;
- preserve per-item results;
- avoid partial cross-scope overreach;
- define all-or-nothing versus best-effort behavior;
- reserve aggregate quota atomically; and
- audit the batch and item outcomes.

Never authorize the first item and assume every other ID belongs to the same
folder.

### 21.8 Background jobs

At enqueue time, store:

- requesting actor;
- authorized source and destination scope;
- requested operation;
- policy version;
- idempotency key;
- resource revision/concurrency token; and
- safe authorization snapshot for audit.

At execution time, revalidate current authority for operations whose policy
requires it. Cleanup/retention operations instead validate their narrow
server-owned claim and holds.

## 22. Administrative access

### 22.1 Control plane versus data plane

Platform administration should grant:

- user/license management;
- organization provisioning;
- operational job visibility;
- policy configuration;
- retention hold management; and
- redacted diagnostics

without automatically granting normal product-data access.

### 22.2 Explicit support elevation

If support staff sometimes need user-data access, use:

- a separate capability;
- explicit reason/ticket;
- short duration;
- visible elevation indicator;
- strong audit;
- optional user/organization notification; and
- field-level redaction where possible.

Do not hide a global bypass inside every `isAdmin` check.

### 22.3 Scoped organization management

An organization manager sees only the organization's permitted control plane.
The response projects:

- can manage staff;
- can manage subjects/clients;
- can invite each role;
- can manage shared devices;
- can manage organization record types/settings; and
- owner-only actions.

The client does not translate “manager” into this list.

### 22.4 Operations endpoints

Cleanup, repair, export, backfill, and migration operations should require
explicit operations capabilities. They should support:

- dry run;
- bounded scope;
- redacted output;
- idempotency;
- progress status;
- cancellation where safe;
- audit correlation; and
- retention of execution evidence.

## 23. Caching and invalidation

Authorization is read-heavy, but caching it carelessly weakens revocation.

### 23.1 Cache safe inputs

Good cache candidates:

- product capability summary with revision key;
- organization membership summary with updated-at/version;
- folder permission projection version;
- public policy definitions; and
- quota projection with freshness state.

### 23.2 Key by policy dependencies

A cached decision key should include enough revision state:

```text
actor
resource
operation
resource_revision
grant_revision
entitlement_revision
policy_version
```

If this is impractical, use short TTLs and active invalidation.

### 23.3 Invalidation events

Invalidate on:

- grant add/change/remove;
- folder move;
- organization membership/manager change;
- subject assignment change;
- delegated relationship revoke;
- entitlement revision;
- account suspension;
- resource lifecycle change;
- retention hold change; and
- policy deployment.

### 23.4 Deny caching

Short-lived deny caching can reduce repeated expensive checks, but ensure newly
granted access becomes visible promptly. Do not cache authentication or
entitlement failures indefinitely.

### 23.5 Client caches

Client query caches should invalidate affected projections after:

- sharing mutation;
- leave/revoke;
- move;
- organization change;
- entitlement refresh;
- quota update; and
- archive/delete.

The server response can include affected resource/folder IDs to make
invalidation precise.

## 24. Audit architecture

### 24.1 Audit both access and mutation where appropriate

High-sensitivity systems may audit:

- subject profile reads;
- report/evidence reads;
- signed download issuance;
- membership and relationship changes;
- entitlement changes;
- quota overrides;
- exports;
- support elevation;
- cleanup;
- permission repair; and
- destructive operations.

Avoid writing one audit row for every low-value list rendering if it creates
noise without security value. Define audited event classes.

### 24.2 Audit fields

An audit event can include:

```text
event_id
occurred_at
actor_id or service_identity
session_id
operation
resource_type
resource_id
scope_type
scope_id
decision
reason_code
authority_basis
policy_version
request_id
metadata_redacted
```

Do not include raw secrets, tokens, report bodies, file contents, or sensitive
answers in authorization audit metadata.

### 24.3 Denial auditing

Audit selected denials:

- repeated access to another subject;
- attempts to cross workspace boundaries;
- invalid live-token scope;
- support bypass failures;
- retention-hold bypass attempts; and
- quota-reservation tampering.

Ordinary expired-session failures may belong in security logs rather than the
domain audit ledger.

### 24.4 Explainability

Provide internal tooling that answers:

- Why can this actor see this resource?
- Why is authoring read-only?
- Which grant is explicit versus inherited?
- Which entitlement disabled the operation?
- Which subject relationship authorized the report?
- Why is cleanup blocked?
- When will retention become eligible?

This is much easier when decisions return typed reasons rather than bare
booleans.

## 25. Error contract

Use stable status and error-code semantics.

| Condition | Typical status | Example code |
| --- | --- | --- |
| no valid session | 401 | `authentication_required` |
| relationship/grant absent | 403 | `resource_access_denied` |
| feature entitlement absent | 402 or 403 | `entitlement_required` |
| quota exhausted | 409 or 429 | `quota_exceeded` |
| usage still calculating | 409 or 503 | `quota_state_pending` |
| stale resource/capability | 409 | `authorization_context_changed` |
| archived lifecycle | 409 | `resource_not_active` |
| held from cleanup | 409 | `retention_hold_active` |
| resource hidden from actor | 404 | `not_found` |

Whether to return 403 or 404 for unauthorized resources is a threat-model
choice. Use 404 when existence itself is sensitive, and keep the internal audit
reason precise.

The response may include:

- safe reason code;
- human message;
- retryable boolean;
- current capability projection;
- quota summary; and
- correlation ID.

Never reveal the identity of an inaccessible owner or organization to explain a
denial.

## 26. Testing strategy

Authorization tests should be matrix-driven and adversarial.

### 26.1 Policy unit tests

For each operation, test combinations of:

- role/grant;
- authority basis;
- entitlement;
- lifecycle;
- organization eligibility;
- subject relationship;
- quota state; and
- admin/support scope.

Pure policy functions make this inexpensive.

### 26.2 Query authorization tests

Seed multiple isolated tenants and verify:

- list counts do not include inaccessible rows;
- pagination cannot skip into another tenant;
- search does not reveal names or snippets;
- nested resource IDs cannot escape parent scope;
- hidden ancestors remain hidden;
- report assets require report access;
- organization changes revoke content eligibility; and
- contact-only relationships grant no private access.

### 26.3 Folder inheritance tests

Cover:

- owner/edit/view inheritance;
- direct stronger and weaker grants;
- removing a direct grant;
- moving a subtree;
- sharing a nested folder;
- hidden ancestors;
- organization-root eligibility;
- delegated fallback authority;
- dirty row detection;
- missing and extra inherited rows; and
- audit repair.

### 26.4 Transaction race tests

Exercise:

- grant revoked between preflight and mutation;
- folder moved during create;
- entitlement revoked during save;
- two concurrent quota reservations;
- retention restored while purge is claimed;
- hold created immediately before object deletion;
- invitation accepted/revoked concurrently; and
- live token issued while membership changes.

Require safe outcomes and no partial unauthorized writes.

### 26.5 Quota tests

Verify:

- concurrent reservations cannot over-admit;
- abandoned reservations expire;
- actual size replaces declared size;
- pending projection is not treated as zero usage;
- deletion remains possible when full;
- organization allowance excludes suspended members;
- negative/overflow byte values are rejected; and
- cross-workspace reservations are impossible.

### 26.6 Retention tests

Cover:

- entitlement loss starts an epoch;
- replacement paid entitlement does not;
- restoration cancels active epochs;
- restart rules after a later loss;
- due-job claim with `SKIP LOCKED`;
- lease expiry;
- root ownership change;
- hold blocking;
- exact-root isolation;
- preservation of required account/audit records;
- retry/backoff;
- idempotent partial cleanup; and
- account deletion sharing the same ordered purge primitive safely.

### 26.7 Live authorization tests

Verify:

- token permissions are explicit;
- filters cannot be broadened;
- expired/revoked tokens fail;
- contract-version mismatch fails;
- inaccessible tables/fields never project;
- grant revocation ends or fails refresh;
- asset allowlists are exact; and
- stream messages remain sanitized.

### 26.8 Browser tests

At desktop and mobile widths:

- actions match server capabilities;
- direct URL navigation still gets server denial;
- read-only explanations render correctly;
- quota warnings do not hide cleanup;
- organization suspension is distinct from non-membership;
- workspace roots do not leak hidden ancestors;
- revocation removes cached content/actions; and
- no component enables a mutation from role checks alone.

## 27. Migration and rollout

### 27.1 Inventory scattered checks

Before adopting projections, search for:

- role string comparisons;
- `isAdmin` data-plane bypasses;
- plan/tier comparisons;
- client-side folder-role helpers;
- routes that load resources before filtering;
- object reads authorized only by asset ID;
- background jobs storing no requester/scope;
- live streams with broad read access; and
- cleanup scripts using interactive credentials.

Classify each by operation.

### 27.2 Introduce typed policy helpers

Add server helpers and migrate one domain at a time:

1. folder reads;
2. folder mutations;
3. folder-owned content;
4. assets;
5. organizations;
6. subject data;
7. reports/evidence;
8. schedules;
9. live subscriptions;
10. quotas; and
11. cleanup.

### 27.3 Add capability projections

Extend API responses without removing old role fields immediately. Update
clients to consume capabilities/actions. Instrument old role-based paths.

### 27.4 Shadow decisions

For high-risk changes:

- enforce the old policy;
- evaluate the new policy in shadow mode;
- log redacted mismatches;
- investigate;
- backfill grants/materializations;
- enable new enforcement; and
- remove old checks.

Never send shadow-allowed data to the client.

### 27.5 Materialize effective grants

Backfill:

- explicit role from direct grants;
- effective role;
- authority basis;
- projection version; and
- dirty state.

Run permission audit before and after switching reads.

### 27.6 Version policies

Record policy versions in:

- audit events;
- live tokens;
- cleanup claims;
- long-running job requests; and
- optional decision diagnostics.

Policy versioning does not mean every decision remains valid forever. It
provides explainability and migration control.

## 28. Performance considerations

### 28.1 Batch authorization inputs

For a folder slice, load:

- folders/content;
- one batched effective membership set;
- one entitlement projection;
- necessary lifecycle/quota summaries; and
- reusable subject/organization access maps.

Avoid one permission query per card.

### 28.2 Filter early

Push authorization predicates into SQL before:

- full-text search;
- expensive joins;
- aggregation;
- pagination;
- vector retrieval; and
- live candidate selection.

Post-filtering is defense-in-depth, not the primary boundary.

### 28.3 Materialization tradeoff

Materialized effective grants improve read speed but require:

- authoritative direct grants;
- deterministic recalculation;
- dirty markers;
- audit/repair;
- query-time eligibility checks; and
- careful moves/revocations.

For small trees, recursive SQL at read time may be simpler. Choose based on
measured load.

### 28.4 Avoid capability explosion

Do not persist a row for every possible capability. Persist stable authority
facts and project operation capabilities.

### 28.5 Snapshot consistency

Capabilities and data in one response should come from a consistent database
snapshot. Otherwise the response can show content under one grant revision and
actions under another.

## 29. Anti-patterns

### Global `isAdmin` in every data query

This silently converts control-plane administration into universal private-data
access.

### Client-only capability helpers

They are easy to bypass and inevitably drift from routes.

### One role enum for every domain

Folder editor, organization manager, subject delegate, and platform operator
are different authorities.

### Plan names in domain services

Services should consume capability projections, not marketing tiers.

### Quota as authorization

A full workspace remains owned and readable. Quota only blocks admitted
consumption.

### Asset access by identifier possession

Identifiers are not secrets and do not prove relationship to the asset.

### Long-lived live tokens with broad table access

They turn a temporary relationship into durable database read authority.

### Applying a preflight decision after a race

Sensitive mutations must re-evaluate current policy in the transaction.

### Copying all user permissions into a background job

Jobs need bounded resource/operation context, not impersonation.

### Cleanup as an admin shell script

Retention and garbage collection need candidate classification, holds,
idempotency, audit, and bounded server-owned authority.

### Deleting on entitlement-change request

Use a retention epoch and revalidate at purge time.

### Materialized permissions with no repair path

Projection drift is inevitable without audit, dirty state, and deterministic
recalculation.

### Showing hidden ancestry

Breadcrumbs, counts, search context, and error messages can leak inaccessible
workspace structure.

## 30. Implementation checklist

### Authority model

- [ ] Authentication, control-plane roles, folder grants, organization roles,
      personal relationships, entitlements, quotas, lifecycle, and cleanup are
      separate.
- [ ] Every relationship type has an explicit capability contract.
- [ ] Resource scope is resolved from the database.
- [ ] Authority basis is explainable.

### Server enforcement

- [ ] Named policy helpers replace scattered role checks.
- [ ] List queries filter before pagination/aggregation.
- [ ] Mutations recheck policy in a transaction.
- [ ] Batch operations authorize every scope.
- [ ] Background jobs carry bounded operation context.
- [ ] Assets derive access from an owning/linked resource.

### Capability projection

- [ ] API responses include operation-shaped capabilities or actions.
- [ ] Workspace roots include role, authority basis, and authoring state.
- [ ] Quota and retention states are explicit.
- [ ] Clients do not combine account roles and domain grants.
- [ ] Deep links still rely on server denial.

### Folders and workspaces

- [ ] Direct and effective grants are distinguishable.
- [ ] Inheritance is deterministic.
- [ ] Moves recalculate subtrees.
- [ ] Hidden ancestors remain hidden.
- [ ] Permission audit detects missing, extra, dirty, and mismatched rows.
- [ ] Repair uses direct grants as truth.

### Organizations and subjects

- [ ] Organization membership exercisability is separate from membership.
- [ ] Manager and owner operations are explicit.
- [ ] Organization role does not bypass folder checks.
- [ ] Subject assignments and personal relationships are independently checked.
- [ ] Contact relationships do not imply private-data access.

### Entitlements and quotas

- [ ] Product tiers compile to capabilities.
- [ ] Entitlement loss has explicit read-only/suspension behavior.
- [ ] Quota checks reserve capacity atomically.
- [ ] Unknown usage is not zero.
- [ ] Cleanup remains possible when full.

### Retention and cleanup

- [ ] Entitlement loss creates an append-only epoch.
- [ ] Restoration cancels due work.
- [ ] Workers claim with leases and skip-locked semantics.
- [ ] Purge revalidates entitlement, ownership, and holds.
- [ ] Cleanup claims are narrow and non-interactive.
- [ ] Dry run and apply share one classifier.
- [ ] Object-store and database deletion have explicit retry state.

### Live and audit

- [ ] Live tokens bind exact scope, filters, permissions, TTL, and contract
      version.
- [ ] Revocation prevents refresh and limits token lifetime.
- [ ] Sensitive access/mutations are audited.
- [ ] Audit metadata is redacted.
- [ ] Decision reason codes are stable.

### Verification

- [ ] Policy matrix tests cover all planes.
- [ ] Cross-tenant query tests cover counts/search/pagination.
- [ ] Concurrency tests revoke grants and change lifecycle mid-mutation.
- [ ] Quota and retention races are covered.
- [ ] Browser tests assert projected actions.
- [ ] No client role expression is relied upon as enforcement.

## 31. Definition of a healthy authorization system

The architecture is healthy when:

1. every protected operation has one named server policy;
2. authoritative grants and relationships are typed by domain;
3. resource scope comes from stored relationships rather than request claims;
4. folder inheritance is deterministic, auditable, and repairable;
5. workspace roots explain personal, organization, and shared access without
   becoming a second permission store;
6. entitlement and quota restrict feature exercise without corrupting
   ownership;
7. reports and immutable evidence retain access according to explicit policy;
8. live updates cannot exceed the corresponding HTTP authorization;
9. cleanup can safely finish after interactive access ends without becoming an
   administrator bypass;
10. clients render server capabilities instead of scattering role checks;
11. transactional mutations remain safe under concurrent revocation; and
12. operators can explain and audit why a decision was made.

The governing principle is simple:

> Store authoritative relationships, evaluate concrete operations on the
> server, and project the result as capabilities.

That keeps policy centralized without forcing every domain into one role
hierarchy, and it lets web, mobile, background, live, quota, and retention
systems share the same source of truth.
