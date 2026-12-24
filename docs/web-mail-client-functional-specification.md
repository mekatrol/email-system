# Web Mail Client — Functional Specification

| Document control | Value |
|---|---|
| Document ID | WMC-FS-001 |
| Version | 1.0 — proposed baseline for review |
| Date | 25 December 2026 |
| Owner | Product owner |
| Audience | Product owner, UI/UX designers, developers, security reviewers, testers and AI implementation agents |
| Specification type | Functional product requirements and externally observable quality requirements |
| Status | Draft for approval; not an architecture or implementation specification |

## Contents

- [1. Purpose and how to use this document](#1-purpose-and-how-to-use-this-document)
- [2. Scope](#2-scope)
- [3. Email concepts and terminology](#3-email-concepts-and-terminology)
- [4. Actors and business objects](#4-actors-and-business-objects)
- [5. Sign-in, session and account lifecycle](#5-sign-in-session-and-account-lifecycle)
- [6. Roles, permissions and mailbox access](#6-roles-permissions-and-mailbox-access)
- [7. Mailbox presentation and shared catch-all behavior](#7-mailbox-presentation-and-shared-catch-all-behavior)
- [8. Sender identities and original-recipient reply rules](#8-sender-identities-and-original-recipient-reply-rules)
- [9. User experience and navigation](#9-user-experience-and-navigation)
- [10. Reading, displaying and inspecting messages](#10-reading-displaying-and-inspecting-messages)
- [11. Compose, reply and forward](#11-compose-reply-and-forward)
- [12. Drafts, submission status and Sent mail](#12-drafts-submission-status-and-sent-mail)
- [13. Folders, message organisation and deletion](#13-folders-message-organisation-and-deletion)
- [14. Search, sorting and conversation retrieval](#14-search-sorting-and-conversation-retrieval)
- [15. Attachments and inline content](#15-attachments-and-inline-content)
- [16. Synchronisation, concurrency and failure handling](#16-synchronisation-concurrency-and-failure-handling)
- [17. Contacts, user settings and notifications](#17-contacts-user-settings-and-notifications)
- [18. Administration and operations](#18-administration-and-operations)
- [19. Cross-cutting cybersecurity, privacy and resilience requirements](#19-cross-cutting-cybersecurity-privacy-and-resilience-requirements)
- [20. Data lifecycle, backup, restoration and operational qualities](#20-data-lifecycle-backup-restoration-and-operational-qualities)
- [21. Security verification and release acceptance strategy](#21-security-verification-and-release-acceptance-strategy)
- [22. Boundary with Postfix and Dovecot; potential replacement](#22-boundary-with-postfix-and-dovecot-potential-replacement)
- [23. Functional acceptance scenarios](#23-functional-acceptance-scenarios)
- [24. Optional future enhancements (not baseline release gates)](#24-optional-future-enhancements-not-baseline-release-gates)
- [25. Assumptions, open decisions and required architecture inputs](#25-assumptions-open-decisions-and-required-architecture-inputs)
- [26. Release definition of done](#26-release-definition-of-done)
- [27. References and protocol context](#27-references-and-protocol-context)

## 1. Purpose and how to use this document

The product is a secure, browser-based email client for one organisation or privately operated mail environment. A person signs in once using their own application account, then works with all mailboxes they are authorised to access. Each mailbox appears as a separate account-like area with its own Inbox, folders and message state. One or more shared mailboxes may be available, including a catch-all mailbox that receives mail addressed to otherwise unassigned addresses in a managed domain.

A defining requirement is **identity-correct replying**: a reply normally uses the address at which the incoming mail was originally received, even when the message was routed to a different storage mailbox. Receiving or reading a message does not, by itself, authorise a person to impersonate an address. The original delivery recipient, the mailbox that stores the message, the acting user and the permitted outgoing sender must remain distinct concepts.

This specification defines what the system must do, what users should see, what conditions permit or prevent actions, and how successful behavior can be verified. It is a contract for subsequent architecture, technical design, threat modelling and implementation specifications. It does not select databases, component boundaries, libraries, hosting infrastructure, APIs, storage schemas, authentication protocols or implementation algorithms.

### 1.1 Requirement conventions

- **MUST / MUST NOT:** Mandatory baseline requirement; release-blocking unless formally waived by the product owner and security reviewer. Requirements cannot be waived in ways that compromise basic authorisation or integrity.
- **SHOULD / SHOULD NOT:** Recommended product behavior. A documented reason, user impact and any alternative are required if deferred.
- **MAY:** Optional enhancement; not required for baseline acceptance.
- **Baseline:** The first production-capable release, not a minimal insecure prototype.
- **Future:** Explicitly excluded from baseline unless separately approved.
- **Proposed:** A decision supplied by this specification where the originating brief did not give an answer. Review items are collected in section 25.
- Requirements carry stable IDs (e.g. `IDN-001`). Each ID refers to the entire requirement on that list item, including its conditions and outcomes. IDs must never be reused for unrelated behavior.
- Acceptance scenarios identify observable outcomes and reference requirement IDs. They complement, rather than replace, every normative requirement in the document.
- The order of precedence is: explicit approved business rules, mandatory security and privacy constraints, then convenience preferences. If rules conflict or required information is unavailable, fail closed and explain the outcome safely.

### 1.2 Product principles

1. **One person, one login, multiple mailboxes.** No need to switch accounts or share passwords to access assigned mailboxes.
2. **Separation by default.** A person's login identity, storage mailbox, original delivery recipient and outgoing sender identity are independent.
3. **Private by default.** Access must be explicitly granted, checked each time, and revoked effectively. No mailbox is visible just because its address belongs to the same domain.
4. **Safe by default.** Email content, attachments and sender-controlled headers are untrusted data; opening a message must not execute code or silently disclose that it was read.
5. **Predictable mail behavior.** Actions have an explicit scope. Mail is never silently deleted, duplicated, sent under the wrong identity, or represented as delivered when it was only submitted.
6. **Desktop productivity in the browser.** Familiar mail workflows inspired by classic desktop Outlook, with an original, visually distinct interface: dense folder/message panes, reading pane, composition, search, navigation and keyboard efficiency.
7. **Backend portability.** Users should not need to relearn mail workflows if the mail storage/access service changes.
8. **Accountability.** A shared From address never obscures which authenticated person performed a sensitive action in the system's restricted internal audit records.
9. **Accessible and understandable.** Core functionality should be usable without knowledge of SMTP, IMAP or mail-routing internals.
10. **No implicit trust in the browser.** Every action must remain safe when attempted outside the graphical UI.

## 2. Scope

### 2.1 In scope for the baseline

- Single sign-in to the web application, account administration, multi-factor authentication, session controls and recovery.
- Multiple independently presented personal, delegated and shared mailboxes attached to one user session.
- A shared catch-all Inbox and safe, policy-controlled sending as original recipient addresses.
- Receiving, organising, reading, searching, composing, replying, forwarding, sending, draft saving, attachments, flags, categories, signatures and common productivity operations.
- Folder hierarchy, unread counts, sorting, filtered views and message threading.
- Fine-grained access control, per-user preferences, shared state, restricted audit records and administrative controls.
- Interoperation with the existing managed Postfix/Dovecot mail environment through SMTP and IMAP, including reliable access to trusted original delivery information.
- Failure handling, concurrency, reconciliation, backup/restore expectations, accessibility and measurable readiness checks.
- A clearly defined functional boundary if the application later takes over Dovecot responsibilities.

### 2.2 Out of scope for the baseline

- Writing a replacement SMTP transfer agent for receiving and relaying public Internet email; Postfix remains the intended mail transport.
- Implementing an IMAP server, replacing Dovecot, delivering incoming mail to a new store, or promising compatibility with third-party mail clients without a separate approved expansion (section 22).
- Arbitrary external email provider account aggregation; baseline uses administrator-managed mail infrastructure. Additional servers/providers may be separately assessed.
- Calendar, meeting scheduling, tasks beyond email flags, chat, video calling, Exchange-specific services, contacts synchronisation with external systems and office suite features.
- Public sign-up, open SMTP relaying, disposable-address services, bulk marketing/campaign sending and unrestricted outgoing sender impersonation.
- Full offline email access, persistent browser mailbox caches, native mobile/desktop applications and browser extensions.
- A requirement to reproduce Outlook branding, icons, ribbon, exact screen layout or proprietary interface.
- Architecture, code, deployment design, database selection, migrations implementation, protocol library selection and performance tuning techniques.
- Optional extensions in section 24 are not baseline commitments.

### 2.3 Fixed technology constraints

| Area | Constraint |
|---|---|
| Server application | Latest supported Microsoft .NET Long Term Support (LTS) release at the commencement of implementation; as of 25 December 2026, .NET 10 LTS. Use supported security patches throughout the product lifecycle. |
| Frontend | Vue.js, using a supported production version at implementation time. |
| Outgoing mail | SMTP submission to the managed Postfix service (or an explicitly approved equivalent interface if separately specified). |
| Mailbox access | IMAP to managed Dovecot for the baseline. |
| Deployment | Browser-based application with an application server; detailed deployment decisions deferred. |
| Security baseline | Current OWASP Application Security Verification Standard (ASVS), at least Level 2 as a proposed verification target, with risk-selected higher-assurance controls. See section 21. |

The web application's server component is not the same thing as a mail transport server or IMAP server. A later design may replace Dovecot, but nothing in the baseline assumes that it has already done so.

## 3. Email concepts and terminology

This section is introductory and deliberately avoids assuming previous mail-system knowledge.

| Term | Meaning |
|---|---|
| Email address | A name such as `alex@mydomain.com` identifying a destination or sender; it may belong to a mailbox, be an alias or be routed to a catch-all. An address need not have its own mailbox. |
| Domain | The portion after @, e.g. `mydomain.com`. An organisation may control one or more domains. |
| Application user | An authenticated human account using the application. It is not necessarily an email address or a mail-service account. |
| Mail-service account | An account at the backend mail service, possibly used to access one or several storage areas. It is not a substitute for identifying the human user. |
| Mailbox | For this product, a logical collection of folders and messages, presented as a separate account-like root in the UI. In IMAP terminology, an individual folder such as INBOX is also called a mailbox; in this specification the phrase "IMAP folder" disambiguates that meaning. |
| Personal mailbox | A mailbox intended primarily for an individual. A person may have several. |
| Delegated mailbox | An existing mailbox to which another user has explicit, limited access. |
| Shared mailbox | A single mailbox accessible to multiple individually authenticated users, each with their own permissions. It is not a series of private copies. |
| Catch-all mailbox | A shared or personal mailbox receiving messages for configured addresses that do not have an explicit route, according to mail routing policies. E.g. mail addressed to `xyz@mydomain.com` may be delivered into `catchall@mydomain.com`. |
| Alias | An additional address routed to an existing mailbox. An alias does not automatically grant Send As permission or create another Inbox. |
| Sender identity | An outgoing email address and associated approved display name, optionally with a signature and Reply-To policy. It is something a user may be authorised to use. |
| Send As | Permission to send with a particular visible From address, subject to mailbox context and mail policy. The actual acting user is still accountable internally. |
| SMTP | Simple Mail Transfer Protocol; used to submit and transfer messages. SMTP submission acceptance does not mean the destination person received or read the message. |
| IMAP | Internet Message Access Protocol; used to list folders, access stored messages and modify their state. |
| Postfix | The existing mail transfer/submission and routing service. It can be responsible for accepting Internet mail, redirecting recipients, passing messages for storage and submitting outgoing mail for delivery. |
| Dovecot | The existing mail storage/access service, typically providing IMAP and potentially other functions such as local delivery, filtering and authentication. The exact installation must be inventoried by the architecture phase. |
| Inbound / outbound | Mail arriving at the organisation / mail sent out from it (or submitted to its outgoing transport). |
| Message header | The structured metadata of a message: e.g. From, To, Cc, Subject, Date, Message-ID, Reply-To. Many fields are supplied by the sender and can be missing, misleading or forged. |
| Message body / MIME | The content of an email; it can include plain text, HTML, inline resources, attachments and nested messages. MIME describes these content parts. |
| SMTP envelope | Delivery instructions used during transfer, separate from visible message headers: envelope sender and envelope recipient(s). |
| Original delivery recipient | The actual local address accepted for delivery before relevant alias/catch-all rewriting at the organisation's trusted mail boundary, associated with this specific mailbox delivery. It is not necessarily visible in To/Cc. |
| Final delivery destination | The mailbox or address where the message was ultimately stored after local routing. |
| To / Cc / Bcc | Primary recipients / visible copied recipients / blind copied recipients. Bcc addresses are not ordinarily disclosed to other recipients. |
| From | Visible author address used by recipients to identify a message's apparent sender. |
| Reply-To | Optional header suggesting the destination for a response. It does not authorise the outgoing From identity. |
| Envelope sender | SMTP bounce/return address relevant to transport; it may legitimately differ from visible From. It must be controlled under the outbound mail policy, not freely editable by end users. |
| Message-ID | A message header intended to identify a message, which may be absent, duplicated or forged. Not a trustworthy sole identity for storage records or authorisation. |
| Thread / conversation | Messages presented as related replies or forwards. A thread is a UI grouping; it does not remove mailbox boundaries or change permissions. |
| Read / unread | Message state indicating whether it is considered seen. It is not proof an individual read or understood it. |
| Sent / Draft / Trash / Junk / Archive | Special-purpose folders for submitted mail, unfinished compositions, deleted-but-recoverable mail, suspected unwanted mail and retained mail respectively. |
| Quarantine | Restricted holding area for items blocked by security policy, distinct from an ordinary Junk folder. |
| Bounce / delivery status notification (DSN) | A message or status indicating attempted delivery failed, was delayed or otherwise changed. It is not a guaranteed notification for all failures. |
| SPF / DKIM / DMARC | Domain-level mechanisms relevant to authenticating mail and applying sender-domain policy. Their results are signals, not guarantees that a message or link is safe. |
| MFA | Multi-factor authentication: using independent authentication factors rather than relying on a password alone. |
| Authorisation | Determining whether an authenticated user is permitted to perform a particular action on a particular resource. |
| Audit event | Restricted record of who performed or attempted an accountable action, its target, time and outcome. Not a general copy of email content. |
| Retention | Policy describing how long data is kept and when it may be removed, including exceptions such as preservation holds. |

**Example — four different values for one message.**

- Human using the application: Alex, signed in under an individual login.
- Message's original local delivery recipient: `xyz@mydomain.com`.
- Storage mailbox: `catchall@mydomain.com`.
- Outgoing From for a reply: `xyz@mydomain.com`, provided Alex is specifically authorised under the catch-all sender policy.

The message's sender might be `customer@example.net`. That address is a candidate destination for the reply, not the From address of the reply.

## 4. Actors and business objects

### 4.1 Actors

| Actor | Expected responsibilities |
|---|---|
| Standard user | Operates their own assigned mailboxes and approved identities. |
| Shared mailbox member | Uses a shared mailbox with individual grants; can be read-only, an operator or a sender as configured. |
| Mailbox manager | Organises a designated mailbox and, if specifically granted, administers membership or selected mailbox settings. Does not inherit global access. |
| Application administrator | Provisions users, roles, mailbox connections, identities, policies and operational settings. Administration does not imply read access to message content. |
| Security auditor | Reviews explicitly authorised audit events and security posture, normally without access to message bodies. |
| Mail-system operator | Maintains the underlying mail transport/storage/routing, trusted metadata and delivery policies; may be a separate person from the application administrator. |
| External correspondent | Sends mail to or receives mail from addresses managed by the organisation; has no application access by virtue of sending email. |
| External mail client | Optional existing IMAP client modifying backend mail state, where enabled. Its activity is not necessarily attributable to an application user. |

### 4.2 Conceptual information model

This is a business model, not a database schema. Each reference below has a stable logical identity within its scope.

| Object | Required information and relationships |
|---|---|
| User | Stable user identity, login identifier, status, display name, authentication and security settings, assigned roles; zero or more mailbox grants and identity grants. |
| Mailbox | Stable mailbox identity; human-readable name; type (personal, delegated, shared, catch-all); associated backend folder namespace; primary address if applicable; special-folder mappings; availability; retention policy and access grants. |
| Mailbox grant | Person or explicitly defined group; mailbox; allowed actions; start/end/revocation status; grantor and conditions. |
| Address/alias | Address, routing destination and type if known; status; ownership or administered policy. Separate from storage and send rights. |
| Sender identity | Approved address/display-name, authorised context, optional signature and Reply-To restrictions, status, provenance and grant rules. May be fixed or derived for a specific catch-all delivery as described in section 8. |
| Folder | Owning mailbox, hierarchical path, display name, purpose, permissions and availability. |
| Delivered message | Storage mailbox and folder, stable delivery/message reference, message metadata and content; true local routing provenance if available; flags, attachments, processing/security state. Multiple deliveries of similar content may be distinct. |
| Delivery provenance | Original local envelope recipient(s) for this delivery, final destination, trust status, routing metadata and association to the actual stored item. May be missing or ambiguous. |
| Draft | Author, visibility, originating mailbox, selected From identity or unresolved identity, intended recipients, content, attachment state, revision, reply/forward relationship and send status. |
| Submission | Acting user, permitted From identity, destination(s), originating context, submission status, timestamp, correlation reference, sent-copy disposition and errors safe for display. |
| User preferences | Layout, accessibility, default mailbox/identity preferences, signature preferences and notification options within policy. |
| Audit event | Actor, action, scoped target, outcome, timestamp, and security-relevant context; restricted and subject to retention. |

### 4.3 General invariants

- **MOD-001** — A user MAY have access to zero, one or many mailboxes. A mailbox MAY have zero, one or many authorised users. Each user's session MUST be personally attributable.
- **MOD-002** — A mailbox MUST belong to an explicit access boundary; an alias MUST NOT automatically create that boundary or confer access to any mailbox.
- **MOD-003** — Mailbox access and send rights MUST be independently evaluated. Access to one mailbox MUST NOT imply access to another, even if aliases, content, domains, display names or message IDs coincide.
- **MOD-004** — A message's identity for actions MUST include sufficient mailbox/folder/delivery context to avoid operating on the wrong message following a move, deletion, synchronisation, identifier collision or mailbox recreation.
- **MOD-005** — The product MUST preserve the distinction between original incoming headers, trusted delivery metadata, current folder state and application-created annotations.
- **MOD-006** — A user with no mailbox grants MUST be shown a safe no-mailboxes state and appropriate support/contact instructions, not other users' addresses or message counts.
- **MOD-007** — Every user-facing mailbox, message, attachment, draft and outgoing submission action MUST have a well-defined authorisation scope, including derived information such as search matches, counts and notifications.

## 5. Sign-in, session and account lifecycle

- **AUTH-001** — A registered, enabled user MUST be able to sign in once and access all currently assigned mailboxes in the same authenticated session, without separate interactive mailbox passwords for each assignment.
- **AUTH-002** — Public self-registration MUST be disabled by default. Users MUST be provisioned or invited by an authorised administrator through a controlled workflow. Invitations MUST expire and be single use.
- **AUTH-003** — Users MUST enrol in MFA before normal mail use. Privileged administrative and audit access MUST require MFA, with phishing-resistant factors required for privileged accounts as a proposed security baseline; phishing-resistant factors SHOULD be available to all users.
- **AUTH-004** — If passwords are supported, the system MUST prevent common/compromised passwords, support long passphrases and password managers, and apply secure verification, storage and recovery controls. Passwords, authentication secrets, recovery codes and mail credentials MUST NOT be shown to unauthorised parties or logged.
- **AUTH-005** — Authentication responses MUST avoid disclosing whether an account exists, while providing a useful generic failure message. Automated abuse MUST be throttled and monitored without enabling easy account-denial attacks.
- **AUTH-006** — Session creation, renewal and termination MUST protect session identifiers, prevent session fixation and require authenticated session state. Idle and absolute expiry MUST be enforced independently of client-side UI state.
- **AUTH-007** — Users MUST be able to sign out. Sign-out MUST invalidate that session, close authorised ongoing access channels, stop updates and remove sensitive transient data from the application view. Browser back navigation MUST NOT provide access to mailbox content.
- **AUTH-008** — Users MUST be able to review their active sessions (where meaningful) and revoke other sessions. Administrators MUST be able to terminate sessions and disable users. Access revocation MUST take effect for subsequent access checks and not rely on refreshing the page.
- **AUTH-009** — Security-sensitive operations (MFA changes, credential recovery, high-risk administrative changes, policy-designated destructive actions) MUST require sufficiently recent authentication and additional verification appropriate to their risk.
- **AUTH-010** — Account recovery MUST verify entitlement securely, expire recovery credentials, audit recovery and prevent weaker recovery processes from bypassing MFA. Recovery MUST notify the account holder through an approved channel where feasible.
- **AUTH-011** — Application login credentials MUST NOT automatically become SMTP/IMAP credentials. The architecture MUST support one application session, multiple grants and safe backend authentication without displaying backend secrets to users or the browser.
- **AUTH-012** — When authentication expires during composition, the system MUST stop data access and sending instead of posting under an expired session. After the same user's reauthentication, previously saved authorised drafts MUST be recoverable; unsaved changes SHOULD be recoverable only through a secure, same-user mechanism and MUST NOT be exposed to a different user.
- **AUTH-013** — The account security screen MUST show MFA status, recovery options, active sessions and recent relevant security activity, without exposing secrets or confidential operational details.
- **AUTH-014** — Disabled, suspended or deleted accounts MUST be prevented from future authentication; suspension/revocation MUST invalidate effective access. Mailboxes associated with the account MUST NOT be silently deleted.
- **AUTH-015** — Multiple browser tabs for the same authenticated user MUST remain consistent about session expiry, revocation and sign-out. Distinct users sharing a browser profile MUST NOT receive one another's drafts, search suggestions, content or preferences.

## 6. Roles, permissions and mailbox access

### 6.1 Permissions

The application MUST support mailbox-specific grants, not just a global "user/admin" switch. The following capability groups define the authorisation contract. A grant may be more restrictive than this matrix; the table is not an instruction to automatically assign all capabilities to anyone.

| Capability | Visible action / effect |
|---|---|
| Discover | See mailbox name and permitted folder tree. Does not expose counts or content unless those rights are granted. |
| Read | Read permitted messages and message metadata, browse/search permitted folders, view safe body/attachment previews. |
| Download/export | Download original messages or permitted attachments / images; broader export is a separate controlled capability. |
| Update state | Change read/unread status, flags and shared categories. |
| Organise | Move/copy messages within allowed folders and manage permitted labels/organisation. |
| Folder management | Create, rename or remove permitted folders, subject to special-folder and retention constraints. |
| Delete / restore | Move to Trash or restore; permanent deletion is a distinct stronger privilege. |
| Send from identity | Send using an explicitly allowed fixed or context-derived From address. |
| Manage mailbox | Modify mailbox settings or membership only within delegated scope. Cannot grant privileges beyond own authorised delegation. |
| Audit | Access appropriate restricted audit records. |
| Administer service | Provision integrations, accounts, roles and policies. Does not inherently grant message access. |

### 6.2 Illustrative role profiles

| Profile | Read | Update/organise | Soft delete | Send As | Manage membership | Permanent delete |
|---|---|---|---|---|---|---|
| Personal mailbox operator | Yes | Yes | Yes | Separate grant for own identities | No by default | Policy-dependent |
| Shared observer | Yes | No | No | No | No | No |
| Shared operator | Yes | Yes | As granted | As granted | No | No by default |
| Shared manager | As granted | As granted | As granted | As granted | Scoped grant | Separate grant |
| Service admin | No by default | No by default | No by default | No by default | Service policy | No by default |
| Auditor | No by default | No | No | No | No | No |

### 6.3 Access requirements

- **ACL-001** — The system MUST deny access unless explicitly granted by effective policy. Authorisation MUST be checked by the server for every operation and all resource references, including direct requests, subscriptions/updates, attachment fetches, search, previews, bulk operations, exports and background jobs.
- **ACL-002** — Inaccessible mailbox names, message references, folders, recipients, subjects, file names, search counts and sender identities MUST NOT be exposed indirectly through errors, autocomplete, notifications, search indexes, caches or URL manipulation.
- **ACL-003** — Users MUST see only mailbox roots and folders they are permitted to discover. Message and unread counts MUST reflect only data they may read.
- **ACL-004** — Mailbox access does not imply Send As, and Send As does not imply read access; both MUST be checked independently. A reply/forward requires access to the original message and appropriate send permission.
- **ACL-005** — The system MUST honour both application policy and applicable backend restrictions; a disagreement MUST NOT result in expanded access. A connection account with broad mail-service privileges MUST NOT grant end users broader application access.
- **ACL-006** — Grants MUST be assigned, changed and revoked through authenticated and authorised administrative operations; the grantor MUST NOT delegate rights they are not entitled to delegate.
- **ACL-007** — Revocation MUST prevent new reads, sends, downloads, state changes, notifications and search disclosures, including pending/queued actions not already handed to transport. Already disclosed or downloaded content cannot be recalled; the product MUST NOT promise retroactive recall.
- **ACL-008** — A user MUST NOT be able to edit their own permissions or add a mailbox by entering an email address without a controlled authorisation process.
- **ACL-009** — Browser and server actions that work on multiple objects MUST check each affected resource. If a batch partially succeeds, the system MUST identify the allowed/failed actions without exposing inaccessible objects; critical policy failures MUST stop affected actions rather than silently expanding scope.
- **ACL-010** — Moving, copying, exporting or forwarding mail across confidentiality boundaries MUST require relevant source and destination permissions, applicable data-transfer policy, and explicit user intent. Same-domain addresses or common mailbox membership are not a substitute. See sections 11 and 13.
- **ACL-011** — Users with read-only grants MUST NOT be forced to alter shared read status merely by previewing a message. Incompatible controls MUST be unavailable or explain the restriction; manipulating a request MUST NOT bypass it.

## 7. Mailbox presentation and shared catch-all behavior

- **MBX-001** — A user MUST see separate logical mailbox roots, each clearly labelled with its display name and primary address where applicable. Each root MUST preserve its own Inbox, Sent, Drafts, Trash, Junk, Archive and available custom folder mappings, subject to actual availability and permissions.
- **MBX-002** — A user MUST be able to expand/collapse mailbox and folder trees, switch among authorised folders without signing out, and distinguish personal, delegated and shared roots.
- **MBX-003** — Different addresses requiring genuinely independent Inboxes MUST be configured as separate logical mailboxes, not merely aliases. Multiple aliases routed to the same storage mailbox MUST NOT be presented as independent mailboxes by default; a filtered view MAY be offered without duplicating storage.
- **MBX-004** — The shared catch-all MUST appear as its own mailbox root with a functioning shared Inbox. All users granted the appropriate access MUST see the same authorised stored messages, not independent per-user copies.
- **MBX-005** — Changes to shared messages (read state, flags, folder moves, categories, deletions) MUST reflect their shared nature. Proposed baseline: these are shared message states, visible to other authorised members, and personal preferences/favourites remain private. The UI MUST identify actions that affect colleagues.
- **MBX-006** — Each member MUST sign in with a separate user account; shared mailbox credentials MUST NOT be distributed to members. A shared catch-all is a storage/routing concept, not a shared application login.
- **MBX-007** — The message list for catch-all mail MUST optionally display the original local delivery recipient where trusted and permitted, with meaningful missing/ambiguous indicators. Opening a message MUST distinguish the visible To header, actual original local recipient and storage destination.
- **MBX-008** — Shared mailbox operators SHOULD be able to record simple private-to-mailbox workflow information, such as claimed by / assigned to, pending, handled and a note. It MUST be visible only to appropriately authorised members, distinguish from email contents, and not be sent externally.
- **MBX-009** — When supported, handling/assignment MUST indicate the responsible user and time. An apparent simultaneous claim or concurrent action MUST produce a visible conflict outcome rather than silent overwriting. Ordinary receipt or read status MUST NOT imply assignment or completion.
- **MBX-010** — Members MUST receive independent personal notification preferences. Shared Inbox counts MUST accurately represent the shared state, not imply individual unread status unless a separately labelled personal feature is introduced.
- **MBX-011** — Mailbox unavailability MUST be isolated where possible: losing access to one mailbox or its backend connection MUST NOT unnecessarily block working with others. The inaccessible root MUST show a safe status or disappear if permissions were revoked.
- **MBX-012** — A mailbox may be direct, shared, catch-all or delegated in the application without requiring a distinct backend account for every root, provided access boundaries and folder mappings remain unambiguous.
- **MBX-013** — Removing a mailbox from a user's visible list MUST revoke or hide that user's association as requested, not delete server mail or remove other members.
- **MBX-014** — A mailbox manager MUST be able to review membership and effective scoped permissions only where authorised. Users MUST be able to understand why a mailbox is read-only or why Send As is unavailable without exposing other members' privileges.

## 8. Sender identities and original-recipient reply rules

This is a mandatory differentiating feature. The product owner must review the catch-all sender authorisation policy before deployment.

### 8.1 Delivery and identity example

```text
Customer: sender@example.net
        |
        | SMTP delivery recipient: xyz@mydomain.com
        v
Trusted organisation mail boundary (Postfix)
        |
        | Local routing determines that xyz has no separate mailbox.
        | Preserve original local recipient for this delivery.
        v
Shared storage: catchall@mydomain.com (e.g. via Dovecot)
        |
        | IMAP access + trusted original-recipient information
        v
Web mail application
        |
        | Alex signs in, opens message and clicks Reply.
        | Confirm Alex may use xyz in this catch-all context.
        v
Reply draft:
   From: xyz@mydomain.com
   To:   sender@example.net (or valid Reply-To)
        |
        | Send with the selected authorised identity via Postfix.
        v
External recipient sees a reply from xyz@mydomain.com.
```

It is not sufficient to extract an address from the message's To header. Mail can be sent to a Bcc recipient, a list, an alias, multiple recipients, an address not shown in the header, or an unrelated forged To header. SMTP routing information and the visible message header describe different things.

### 8.2 Trusted delivery provenance

- **IDN-001** — The system MUST obtain, preserve and associate trusted original local envelope recipient information with each relevant incoming delivery, before local rewriting makes the information unavailable, including deliveries performed by catch-all routing or aliases.
- **IDN-002** — The trust status MUST distinguish verified local delivery provenance, missing provenance and ambiguous/conflicting provenance. Sender-supplied headers (including To, Cc, Delivered-To, X-Original-To and lookalike fields) MUST NOT be treated as proof of delivery or used to confer Send As authority.
- **IDN-003** — The organisation's trusted mail boundary MUST provide a trustworthy means of establishing provenance for the stored delivery, protecting against pre-existing forged copies of routing metadata and associating metadata with the correct message and delivery. The architecture must choose and validate the mechanism; the product requirement is the trustworthy outcome. IMAP by itself is not a guarantee that original SMTP recipients survive rewriting.
- **IDN-004** — If the integration cannot satisfy IDN-001 through IDN-003 for catch-all mail, the client MUST offer an explicit unresolved-recipient workflow and MUST NOT claim full automatic identity-correct catch-all replies. Reliable provenance is a baseline deployment prerequisite for the automatic behavior.
- **IDN-005** — Where multiple original local recipients were routed into one stored delivery, the system MUST retain all relevant and permitted candidates or mark the provenance unresolved. It MUST NOT silently select an arbitrary identity.
- **IDN-006** — Viewing or copying original-recipient metadata MUST be scoped to the actual authorised delivery. Blind recipients or other delivery paths MUST NOT be disclosed to unrelated mailboxes or external recipients. Delivery metadata MUST NOT be rewritten by ordinary users.
- **IDN-007** — Moving/copying a message across folders or importing it MUST NOT manufacture trusted delivery provenance, extend context-derived send rights, or remove an existing trust condition. Ordinary copies may preserve provenance for information where permitted, but permission to exercise it MUST be evaluated within the new action context.
- **IDN-008** — The system MUST retain the raw visible incoming headers separately from trusted delivery provenance; display both with appropriate labels. It MUST NOT cosmetically swap the original To header with the storage or From address.
- **IDN-009** — For a Bcc delivery with verified provenance, the applicable original local recipient MAY be used as the sender candidate without adding hidden recipients to a reply-all list or exposing any other Bcc destinations.

### 8.3 Identity grants and catch-all policy

Two different classes of send permission are required:

| Class | Example | Permitted use |
|---|---|---|
| Fixed identity | `alex@mydomain.com`, `sales@mydomain.com` | Explicitly granted address; may be used within approved mailbox contexts for new mail, replies and forwards. |
| Context-derived catch-all identity | `xyz@mydomain.com` for a message delivered into shared catch-all | Automatically available only for a qualifying delivery and authenticated user, subject to approved catch-all policy. It need not be created as a permanent mailbox or fixed alias. |

- **IDN-010** — Administrators MUST be able to define and revoke fixed outgoing identities independently of mailbox routing, including address, permitted user/group, originating contexts, approved display name, permitted operations and restrictions.
- **IDN-011** — Catch-all derived sending MUST require an explicit administrator-approved grant to the user/group for that catch-all mailbox and domain. The policy MUST define allowed domains, allowed address scope, exclusions, eligible message context and permitted actions.
- **IDN-012** — A catch-all grant MUST NOT permit arbitrary sending from all addresses in a domain. Proposed secure baseline: derive an identity only for Reply/Reply All to an authorised qualifying delivery with trusted original-recipient provenance; no arbitrary free-text From or new-message use of an unregistered derived identity. Additional permanent identities require explicit approval.
- **IDN-013** — Known personal, shared, protected, reserved, administrative, security and otherwise excluded addresses MUST NOT become usable solely because a message for them was routed into the catch-all. Overlap with an existing identity MUST require a valid separate grant; deny rules override catch-all allowances.
- **IDN-014** — A qualifying delivery MUST correspond to an address in an administrator-controlled domain and accepted routing scope, not an external address or a visually similar domain. Address validation, canonical comparison and alias matching MUST follow authoritative mail-system policy; unsupported or ambiguous address syntax MUST fail safely, not be guessed or globally lowercased in ways that change address meaning.
- **IDN-015** — The authorised-candidate calculation and final send permission MUST occur on the server. A browser-submitted From field, hidden field, cached list, draft or altered request MUST NOT be considered proof of authority.
- **IDN-016** — Identity revocation, policy changes or loss of original-message access MUST be re-evaluated before submission and before any deferred transport handoff. The system MUST stop the affected send and keep the draft recoverable only for authorised users.
- **IDN-017** — The mail submission service MUST enforce an authorised envelope/From policy consistent with the application, including no arbitrary unauthorised sender rewriting or open relay. Submission must be rejected if the actual permitted visible From cannot be used.
- **IDN-018** — Users MUST be able to review their current permitted outgoing identities and any restrictions relevant to composition. They MUST NOT see other users' private addresses or impersonation options, except where authorised to read those addresses as normal email content.
- **IDN-019** — Any permitted identity used to reply as an alias or catch-all address MUST be used as the actual visible From address in the submitted message (not merely a display-name disguise). Transport envelope sender and bounce handling remain subject to domain policy; recipients must be able to reply back to the intended address unless an explicitly approved Reply-To rule applies.

### 8.4 Default From decision rules

The default selection is determined per draft, not merely by the last identity the user used. "Eligible" means the user is currently authorised to use the identity for the current operation and scope. The selection MUST NOT silently change while the draft is being edited.

| Priority | Condition when starting Reply / Reply All | Result |
|---|---|---|
| 1 | Exactly one verified, relevant original local delivery address and that address is eligible | Select that exact address, including catch-all derived identities and authorised aliases. |
| 2 | Several verified and eligible original local delivery addresses | Present the eligible choices, require an explicit selection; do not guess. |
| 3 | Verified original address(es) exist but no eligible exact identity | Show that the exact recipient identity is unavailable. Require explicit selection of a permitted alternative; prevent sending if none. |
| 4 | Provenance absent/ambiguous; a visible To/Cc address matches exactly one independently granted fixed identity in the current context | Suggest the matching fixed identity labelled as unverified recipient inference; require the user to confirm. Never derive a new identity from the header. |
| 5 | Provenance absent/ambiguous, no unambiguous applicable authorised match | Show unresolved identity. Offer the mailbox's approved default or other context-permitted fixed identities and require explicit selection. If none, draft cannot be sent. |

If several original local candidates exist but only one is eligible, that one MAY be suggested, with an ambiguity warning and mandatory confirmation. If a mailbox is associated with one fixed address and trusted metadata is absent, the same explicit fallback rule applies. Existing historical mail may lack provenance, and the UI must not pretend otherwise.

- **IDN-020** — Reply/Reply All MUST apply the table when a new reply draft is created. For a normal personal address, a verified original recipient with an applicable grant MUST be the default From, even if the user's usual default compose identity is different.
- **IDN-021** — When the user replies to an incoming catch-all mail for `xyz@mydomain.com`, held in `catchall@mydomain.com`, and IDN-010 through IDN-017 allow its derived use, the draft MUST automatically select `xyz@mydomain.com`, not `catchall@mydomain.com`. The user MUST see which address is selected and the originating mailbox.
- **IDN-022** — The user MUST be able to change From to another currently permitted identity through an explicit selection control, including identities associated with another mailbox when cross-context policy permits. Arbitrary editable From text MUST NOT be accepted.
- **IDN-023** — The selected From, actual address, any display name, original mailbox context and sent-copy destination MUST remain clearly visible or immediately inspectable. The interface MUST highlight potentially confusing identity/context changes before send.
- **IDN-024** — New composition MUST default to the selected mailbox's configured eligible fixed identity, or the user's eligible primary fixed identity in a mailbox-neutral view. With no clear eligible default, require selection. Never use a previous unrelated catch-all address automatically.
- **IDN-025** — Forwarding MUST default to an eligible fixed identity associated with the source mailbox/context; a context-derived catch-all identity is not automatically available for forwards under the proposed baseline policy. A separately approved broader policy MAY allow it.
- **IDN-026** — Reopening a draft MUST retain its explicit user-selected From. If it is no longer allowed or the provenance is no longer sufficient, mark it unresolved, request a permitted alternative and block sending. Do not silently substitute another address.
- **IDN-027** — Signatures and approved Reply-To settings SHOULD follow the chosen identity, rather than the storage mailbox. A change MUST NOT overwrite unrelated custom user text without confirmation.
- **IDN-028** — A reply from a shared mailbox MUST NOT insert the actual user's private email address, identity metadata or internal claim/audit information into externally visible fields unless explicitly intended and authorised. Actual user accountability is maintained internally.
- **IDN-029** — Outgoing submission MUST reject header injection, malformed addresses, unsupported address formats, unauthorised From/Reply-To/Sender/transport settings and attempts to misrepresent the permitted identity through crafted display names or message fields.
- **IDN-030** — Permission to send derived replies MUST NOT create a mailbox or permanent address grant. After a reply is sent, the next new composition remains subject to normal identity selection.

### 8.5 Reply identity scenario table

Assume relevant valid grants unless the scenario says otherwise. These are product examples, not infrastructure configuration.

| Incoming delivery / situation | Visible incoming To | Storage | Expected reply From |
|---|---|---|---|
| Direct mail for Alex | alex@mydomain.com | Alex | alex@mydomain.com |
| Mail to Alex's authorised alias billing | billing@mydomain.com | Alex | billing@mydomain.com |
| Catch-all mail for xyz | xyz@mydomain.com | Catch-all | xyz@mydomain.com |
| Bcc mail for xyz | sales@example.net or no relevant To | Catch-all | xyz@mydomain.com, based on trusted local delivery, without disclosing other blind recipients |
| Forged visible To says CEO; verified delivery is xyz | ceo@mydomain.com | Catch-all | xyz@mydomain.com if eligible; CEO must not be derived |
| Catch-all mail with no original delivery provenance | xyz@mydomain.com | Catch-all | Unresolved; no automatic derived xyz identity; choose approved fixed From explicitly |
| Two eligible original delivery recipients | xyz@mydomain.com; test@mydomain.com | Catch-all | Explicitly choose between eligible recipients |
| Verified delivery to excluded address | security@mydomain.com | Catch-all | No derived security identity; require independently authorised alternative |
| Member can read but not send | xyz@mydomain.com | Catch-all | No permitted From; send unavailable unless independent context-specific rights permit it |
| User changes eligible From to sales | xyz@mydomain.com | Catch-all | sales@mydomain.com if explicitly allowed in this context; no silent sender substitution |
| Mail arrives for catchall address itself | catchall@mydomain.com | Catch-all | catchall@mydomain.com only if independently permitted as a fixed identity or explicitly allowed by applicable policy |
| Message has Reply-To different from From | xyz@mydomain.com | Catch-all | xyz@mydomain.com; the reply's destination follows Reply-To rules, not outgoing identity selection |

## 9. User experience and navigation

The application should provide an efficient mail-focused desktop experience using the interaction patterns common to traditional desktop clients, not a visual copy of a proprietary interface. The design system, colours, icons, branding, detailed layouts and screen mock-ups belong to a subsequent UI specification.

### 9.1 Desktop workspace

```text
+-------------------------------------------------------------------+
| App / Search scope + query / Connection status / User menu         |
+-------------------------------------------------------------------+
| New mail | Reply | Reply all | Forward | Move | Flag | Trash | ...  |
+-------------------+-----------------------+-----------------------+
| Mailboxes/Folders | Message list          | Reading pane          |
|                   |                       |                       |
| > Personal A      | Folder / count        | From / To / Subject   |
|   Inbox (3)       | Filter / Sort         | Original recipient*  |
|   Drafts          |                       | Date / security info  |
|   Sent            | Sender  Subject ...   | Attachments           |
| > Personal B      | Sender  Subject ...   |                       |
| > Shared Catchall | Sender  Subject ...   | Safe message body     |
|   Inbox (12)      |                       |                       |
|   Sent            |                       | Reply / Forward       |
+-------------------+-----------------------+-----------------------+
* Shown where relevant and permitted.
```

- **UX-001** — The default desktop workspace MUST provide a mailbox/folder navigation pane, a message list and a reading pane, with a command area for common actions. It MUST be possible to navigate among mailbox roots without returning to an account picker.
- **UX-002** — A user SHOULD be able to resize/collapse panes and choose reading pane right, below or hidden. Layout preferences MUST be personal, not change other users' shared mailbox displays.
- **UX-003** — The folder path/current mailbox MUST remain visible when reading, selecting multiple messages, performing search, or opening a composition from that context.
- **UX-004** — The message list MUST show sender display name/address as appropriate, subject, preview snippet, received/sent date, read state, flags and attachment indication. Catch-all views MUST support the original-recipient column or line. Shared workflow status SHOULD be visible where enabled.
- **UX-005** — Empty, loading, filtered-no-results, unavailable, stale, permission-denied and genuine error states MUST be visually and semantically distinct. Errors MUST provide a safe next action (retry, return, choose mailbox, reauthenticate or contact administrator).
- **UX-006** — Users MUST be able to change sorting and filter at least by date, unread state, flagged state and presence of attachments; filter scope and active filters MUST be evident and easy to clear.
- **UX-007** — The toolbar and context actions MUST expose applicable common actions. Destructive, unavailable and permission-restricted actions MUST be clearly distinguished. Do not rely on hidden controls for security.
- **UX-008** — A user MUST be able to open an individual message into a larger reading view and return to the same folder/list position where practical. Compose and read views SHOULD allow working on multiple messages/drafts without losing the prior mailbox context.
- **UX-009** — Keyboard users MUST be able to traverse mailbox roots, lists, command controls, reading actions and composer with logical focus. Common keyboard shortcuts (new mail, reply, reply all, forward, delete, search, escape and navigation) SHOULD be documented and avoid overriding expected text editing or browser shortcuts.
- **UX-010** — Multi-select MUST display the number and scope of selected messages, distinguish selected messages from current message and apply commands to exactly that selection. A "select all results" action MUST explicitly distinguish all pages from only loaded/visible rows.
- **UX-011** — Reversible operations SHOULD support undo when safe. Undo actions MUST be truthful and MUST NOT imply recall of already submitted email or restoration after irrevocable deletion.
- **UX-012** — Dates and times MUST be readable and consistent with the user's selected time zone, with exact timestamp details available. The system SHOULD provide locale-aware formatting and distinguish delivery time from untrusted sender-reported Date.
- **UX-013** — The application MUST be usable on desktop-class browsers and SHOULD adapt to tablets/small screens using sequential list/detail/composer views rather than requiring all panes side by side. Security and access rules remain identical.
- **UX-014** — Changes or navigation MUST NOT silently discard modified drafts. Users MUST get clear saving/saved/failed state and an explicit choice when unsaved data may be lost.
- **UX-015** — Standard browser navigation SHOULD return to a valid authorised view without repeating a send or destructive action. Deep links to protected content MUST require active authentication and authorisation.
- **UX-016** — Personal favourites SHOULD allow pinning specific folders and mailboxes without copying email or increasing access. A unified Inbox or aggregate unread view MAY be provided, but every row MUST identify its source mailbox and reply behavior MUST retain its original context.

## 10. Reading, displaying and inspecting messages

- **READ-001** — Selecting an authorised message MUST display subject, apparent From, full address on inspection, To, Cc where present and permitted, sent/received timestamp, body and attachments. Missing fields MUST be handled gracefully.
- **READ-002** — A user MUST be able to inspect the expanded header details, including Reply-To, actual original recipient (trusted status), storage mailbox and relevant available mail-authentication results. Raw header/source view MUST be permission-controlled and rendered as inert text or safely downloaded; it MUST NOT execute embedded content.
- **READ-003** — Plain text and safe HTML email MUST be readable. The system SHOULD offer a plain-text view even when an HTML alternative exists. The absence of a usable body MUST produce an understandable status.
- **READ-004** — Reading or selecting a message MUST NOT execute sender-supplied script, form submissions, embedded active documents, unsafe navigation or arbitrary network requests. Email content MUST NOT affect the application UI outside the approved message display boundary.
- **READ-005** — All external email resources (including tracking pixels, remote images/fonts/styles and automatically loaded embeds) MUST be blocked by default. A message-specific opt-in, if allowed, MUST warn about possible sender tracking and follow safe resource retrieval policy. See SEC-010 through SEC-012.
- **READ-006** — Embedded content MUST be treated as part of an untrusted message, even if the sender displays as a colleague or mail authentication passed.
- **READ-007** — Links and addresses MUST be displayed in a way that allows inspection of their actual destination. Suspicious mismatches, unsafe schemes and known malicious destinations MUST be blocked or warned according to policy; no automatic link opening or preview fetching.
- **READ-008** — A user MUST be able to mark messages read/unread explicitly where permitted. Recommended baseline: configurable reading-pane auto-mark behavior, with a visible default delay, applied only with an update-state grant and with clear shared-state implications.
- **READ-009** — Flags for follow-up, answered and forwarded indicators, and categories MUST accurately reflect underlying state or available application metadata; the UI MUST NOT falsely imply an SMTP delivery/read receipt or that another member handled the message.
- **READ-010** — Conversation view SHOULD group related authorised messages using reliable thread references and context; absence of good evidence should yield separate messages. It MUST NOT combine inaccessible mailbox data or treat identical subjects as proof of a single conversation. A conversation may span authorised roots only in an explicitly labelled aggregate view.
- **READ-011** — Print SHOULD produce a readable safe message presentation, excluding unnecessary navigation and avoiding external resource retrieval. Printing/export MUST follow data-loss prevention and permission policy; the product cannot prevent all manual screenshots or physical copying.
- **READ-012** — Missing, malformed, oversized, partially retrieved, encrypted-but-not-supported or unsupported MIME content MUST show accurate limitations and safe available actions. Original mail MUST NOT be modified to disguise parsing errors. Failure in one message MUST NOT prevent other mailbox use.

## 11. Compose, reply and forward

### 11.1 Compose workflow

- **CMP-001** — New mail MUST open an editable composition containing From selection, To, Cc, optional Bcc, subject, body, attachment controls, originating context, send, save/discard and draft status. The selected From address MUST be visible even in compact layouts.
- **CMP-002** — The composer MUST support plain text and basic formatted message content (paragraphs, emphasis, lists, links, quoted text and safe inline images). Formatting MUST NOT permit arbitrary script, active embedded content or unsafe HTML. Pasted external content MUST be safely handled.
- **CMP-003** — Recipients MUST be selectable by valid address, with clear display name and address. The composer MUST allow multiple recipients per field, remove duplicates safely without conflating distinct addresses, validate malformed inputs and handle internationalised addresses only within supported mail-service capability.
- **CMP-004** — Recipient suggestions SHOULD use user-authorised contacts and personal recent-recipient history, with distinction between contact display name and actual address. The system MUST NOT search unrelated mailboxes or reveal private recipients from other users' activity.
- **CMP-005** — User-entered recipients remain explicit; changing display name MUST NOT change the underlying address without a corresponding edit. The UI MUST make lookalike addresses, external domains and unexpectedly large recipient lists inspectable; high-risk sends MUST receive a meaningful confirmation or block under policy.
- **CMP-006** — Cc and Bcc MUST be supported. Bcc MUST remain hidden from other delivered recipients as required by mail semantics; sent-copy visibility MUST be restricted to authorised viewers, including clearly specified shared Sent visibility where intentionally permitted. Bcc must not leak through reply-all, forwarded raw headers, telemetry or notifications.
- **CMP-007** — Sending without any recipient MUST be rejected. Empty subject and substantively empty body SHOULD prompt confirmation rather than silently send. The user MUST be able to cancel before confirmed submission.
- **CMP-008** — The composer SHOULD warn when common attachment intent wording is present but no attachment is added, and MUST show a clear warning for blocked, pending, failed or incomplete attachment uploads.
- **CMP-009** — Users SHOULD be able to configure multiple signatures per authorised identity and choose whether signatures apply to new mail, replies or forwards. Signature content MUST be safe and comply with identity/organisation policy.
- **CMP-010** — Editing, pasting or importing content MUST NOT permit modification of protected routing, authentication, identity or internal metadata fields. Additional custom headers are reserved for separately approved features.
- **CMP-011** — Saving an unfinished message MUST NOT submit it to transport. Users MUST see clear Send and Save actions and MUST be able to discard a draft with confirmation or recovery where applicable.
- **CMP-012** — If browser notifications are enabled, message bodies and sensitive recipients MUST NOT be embedded in notifications by default; composer warnings remain in the authorised application session.

### 11.2 Reply and forward recipients

- **RPL-001** — Reply MUST compose a response to the valid Reply-To address(es) if present and applicable; otherwise to the valid From address(es). Absent, invalid or ambiguous destinations MUST be explicitly resolved by the user. The app MUST NOT use the incoming To address as the reply destination merely because it chooses that address as outgoing From.
- **RPL-002** — Reply All MUST suggest the legitimate reply destination plus visible To/Cc recipients appropriate to the response, removing duplicate addresses and the applicable user's own participating identities/aliases without removing unrelated group members merely because they share a domain. It MUST NOT reconstruct Bcc recipients.
- **RPL-003** — The complete To/Cc/Bcc lists MUST be editable and inspectable before sending. If Reply-To differs suspiciously from From or reply-all would include external or unexpected recipients, the system SHOULD warn according to risk policy. Missing or malformed identity data MUST never be filled with guessed external addresses.
- **RPL-004** — Reply/Reply All MUST quote the original message safely, preserving useful context and excluding hidden recipients, original delivery routing metadata and internally restricted annotations. Users MUST be able to edit quoted content before sending.
- **RPL-005** — Reply and Forward MUST derive appropriate subject prefixes without repeatedly stacking redundant prefixes; replies SHOULD preserve recognised conversation linkage. Message linkage MUST NOT be used as an authorisation mechanism.
- **RPL-006** — Forward MUST start with an empty recipient list by default and provide safe quoting or, where authorised, an explicit forward-as-attachment action. Including original attachments MUST be clear and subject to re-evaluation of file/security and recipient-transfer rules. Metadata included in an original-message attachment may contain sensitive data; policy MUST control and warn about this form of forwarding.
- **RPL-007** — A reply/forward MUST preserve its source-message and source-mailbox context independently of chosen From. Choosing an identity from another mailbox MUST NOT silently transfer confidential shared content into that mailbox's drafts or sent store.
- **RPL-008** — For restricted messages or mailbox policies, external forwarding, copying to another mailbox, downloading or changing outgoing identity MUST be blocked or explicitly permitted according to policy. The system MUST disclose the restriction without exposing inaccessible content.
- **RPL-009** — An incoming or outgoing mail claiming to be a read receipt, delivery report or automatic response MUST NOT trigger unapproved outgoing responses. A requested read receipt MUST be denied by default or presented for explicit policy-controlled user consent.
- **RPL-010** — Multiple members MAY draft replies to a shared message unless prevented by a separately approved workflow. A recent successful reply by another member SHOULD be shown before send, to reduce duplicate replies; assignment indicators are advisory unless an explicit locking policy is introduced. Independent intentional submissions must remain distinguishable from accidental repeated sends.

## 12. Drafts, submission status and Sent mail

### 12.1 Drafts

- **DRF-001** — The application MUST support saving, opening, editing and discarding drafts, associated with the originating mailbox, acting author and selected identity. Drafts MUST include recipients, body, subject, permitted attachments, operation context and reply/forward linkage.
- **DRF-002** — Drafts MUST be saved at regular intervals while editing, with clear saved/saving/failed indicators and a manual save action. A saved status MUST mean durable persistence, not merely presence in the browser.
- **DRF-003** — Proposed baseline: personal drafts and drafts written by a user from a shared mailbox are private to that user by default. Each mailbox root MUST provide access to that user's applicable drafts; shared drafts MUST NOT expose content to all mailbox members simply because the source mailbox is shared. Explicit team-draft sharing MAY be introduced under separate authorisation.
- **DRF-004** — Drafts created by an external authorised mail client SHOULD be accessible where the underlying folder mapping permits and visibility can be enforced. Backend limitations MUST NOT be used to bypass private-draft semantics; communicate differences and document the integration constraint.
- **DRF-005** — If the same draft is edited in two tabs/devices, the system MUST prevent silent overwrite of newer content or offer a clear conflict/recovery choice. Sending a draft from one session MUST update or invalidate its editing state in others.
- **DRF-006** — If a source mailbox/identity grant disappears before send, editing/viewing a draft MUST be reauthorised under its provenance and content-transfer policy. The draft MUST NOT become a loophole for continued access to revoked shared email.
- **DRF-007** — Discarding a draft or removing an attachment MUST NOT change the original message or affect another user's draft. Draft retention and deletion MUST comply with applicable policy.

### 12.2 Submission lifecycle

For this product, clicking Send initiates a request to submit an email to Postfix; it is not an assertion that an external recipient has received it.

| State | Meaning and user outcome |
|---|---|
| Draft | Not submitted; editable as permitted. |
| Validating | User initiated send; required identity, recipients, attachment, session and policy checks in progress. No claim of submission. |
| Pending submission | Send has been accepted by the application for processing, but mail transport has not definitively accepted it. Show progress and cancel only if cancellation can be confirmed before handoff. |
| Submitted | The SMTP service confirmed responsibility for the submitted message/accepted recipients. This is not confirmed final delivery or reading. |
| Submitted, Sent copy pending | SMTP accepted; archival in the intended Sent folder is not yet confirmed. Must not offer a normal retry-send for this condition. |
| Partially accepted / failed recipients | A subset of recipients was accepted in a submission that actually completed; identify accepted vs failed or unresolved recipients when known. A pre-data rejection with no completed submission is not a successful send. |
| Rejected / not submitted | Definitively not accepted by transport. Retain recoverable content and safe error. Allow deliberate retry after correction. |
| Outcome unknown | Communication or system failure prevents determining whether acceptance occurred. Preserve evidence and draft/submission record, surface uncertainty, reconcile before retry. |
| Delivery delayed/failed (later) | An applicable, validated status notification or trusted transport outcome indicates delayed/failed delivery for a previously submitted message. Display separately from submission outcome. |

- **SND-001** — Submission MUST validate the authenticated actor, mailbox/source access, effective identity grant, relevant delivery provenance, recipients, attachment security and size limits, content rules and current policy at the point of authorisation and again as needed before transport handoff.
- **SND-002** — The user MUST see the effective From address, recipient fields and attachments before confirming Send. Sending with changed/unusual identity or across a protected boundary MUST require appropriate additional confirmation. Confirmation MUST NOT override a hard policy denial.
- **SND-003** — The system MUST prevent accidental duplicate submission caused by double clicks, repeated browser requests after timeout, page reload, repeated navigation, concurrent editing tabs or automated retry of the same logical send attempt. Intentional sending again requires a distinct, explicit action.
- **SND-004** — The system MUST NOT indicate successful submission before definitive SMTP acceptance. Network or backend failure after an uncertain handoff MUST result in Outcome unknown, not automatic resend or false success/failure. Users and authorised operators MUST be able to review status and reconcile safely.
- **SND-005** — Definitive acceptance/rejection outcomes MUST remain distinct from future delivery status. Partial recipient rejection MUST be reported accurately without resubmitting to accepted or unresolved recipients by default.
- **SND-006** — Sending MUST apply authorised visible From and transport policies without relying solely on UI validation. If the transfer service rejects the identity, recipients, content or policy, show an appropriate error; never silently send from a different address.
- **SND-007** — After confirmed submission, the application MUST create or ensure a single intended Sent copy containing the actual submitted content and selected From, with access-appropriate recipient visibility and attachment content. Existing mail-service Sent archiving MUST be considered to avoid duplicate copies.
- **SND-008** — If Sent-copy persistence fails after confirmed SMTP acceptance, the system MUST identify the message as submitted but not yet filed, preserve information required to recover its Sent copy and reconcile the filing separately. It MUST NOT send the message again to repair the Sent folder.
- **SND-009** — A successful reply MUST update the original message's answered status where permitted; a failure to synchronise this flag MUST be surfaced/reconciled and MUST NOT cause duplicate sending. Shared members SHOULD see a reliable indication that a reply was submitted, subject to their rights.
- **SND-010** — The application MUST preserve and report the distinction between a deliberate new attempt and a retry of an existing attempt. The actual acting user, selected identity, outcome and context MUST be auditable.
- **SND-011** — Successful messages MUST NOT advertise an ability to recall Internet email. Any undo-send feature MAY only delay initial transport handoff for a clearly defined interval and MUST accurately state whether cancellation succeeded.
- **SND-012** — Outbound messages MUST comply with managed service policy for sender domains, limits, routing and authentication (including relevant SPF, DKIM and DMARC arrangements). The user MUST NOT be given direct control of transport authentication or signing configuration.
- **SND-013** — Delivery notifications or related mail MUST be displayed as received messages with appropriately verified status association where possible. A forged or uncorrelated notification MUST NOT be treated as authoritative proof of outcome.
- **SND-014** — Rate and volume limits MUST apply per acting user and relevant mailbox/identity/domain policy. Suspicious bursts, compromised account activity and attempts to use the service as an open relay MUST be rejected or held by policy and audited.
- **SND-015** — "Send again" from a previously sent message SHOULD explicitly create a new editable draft with current permission and policy checks, rather than repeat an old authenticated operation.
- **SND-016** — Mail transport rejection details shown to standard users MUST be useful but sanitised; raw transport credentials, internal addresses, command traces or other users' delivery details MUST NOT be disclosed.

### 12.3 Sent-copy placement and confidentiality

Proposed default rules:

| Origin / action | Default Sent destination |
|---|---|
| Personal mailbox, permitted identity for that mailbox | That personal mailbox's Sent folder. |
| Shared mailbox, permitted shared/fixed identity | That shared mailbox's Sent folder. |
| Shared catch-all, eligible derived reply address | Catch-all mailbox's Sent folder. It does not create a separate Sent folder for xyz. |
| New mail from an explicitly permitted identity | The configured authorised Sent destination of that identity/current composition context. |
| Changed From crossing mailbox confidentiality boundaries | Do not auto-file into an unrelated mailbox. Require policy permission and an explicitly confirmed, authorised and appropriate destination; block send if no safe destination exists. |

- **SND-017** — Sent-copy destination MUST be determined and validated before sending, independently of the visible From address. The UI MUST disclose it, especially when identity differs from mailbox context.
- **SND-018** — Members with read access to shared Sent MUST see submitted shared correspondence permitted by policy. The system MUST clearly communicate shared visibility for outbound content, including Bcc addresses visible in the stored copy where applicable. No private draft becomes shared simply because a user chooses an identity.
- **SND-019** — When copying across mailboxes would expose restricted original content, attachments or recipient information, the operation MUST be prevented unless expressly allowed by policy and necessary authorisation. The user MUST NOT be able to bypass such restrictions by manipulating destination fields.
- **SND-020** — A user's own unrelated mailbox MUST NOT receive a private or shared Sent copy automatically unless this is expressly configured, permitted and visible to the user.
- **SND-021** — A shared Sent copy MUST preserve the externally used From. Restricted audit/handling details may identify the actor internally to entitled reviewers; the application MUST NOT change the outgoing message to reveal that identity without approved intent.

## 13. Folders, message organisation and deletion

- **FLD-001** — The product MUST show available mailbox folder hierarchies and support browsing nested folders. Folder paths MUST be interpreted within the correct mailbox rather than globally by display name.
- **FLD-002** — Inbox, Sent, Drafts, Trash, Junk and Archive MUST be mapped to the mail service's appropriate folders or clearly labelled application-provided equivalents. The UI MUST NOT guess where a destructive operation will go. Missing/invalid special-folder configuration MUST be identified and safely resolved.
- **FLD-003** — Authorised users MUST be able to create, rename and delete permitted folders. System/special folders MUST be protected from unsafe removal or renaming; naming constraints and conflicts MUST produce safe, understandable errors.
- **FLD-004** — Deleting a folder containing messages or subfolders MUST show the affected scope and require confirmation, respect retention and permanent-delete privileges, and prevent accidental broad removal. No silent recursive destructive operation.
- **FLD-005** — Users with appropriate rights MUST be able to move and copy one or more messages within permitted folders. Move MUST mean removal from the source only after the intended destination state is confirmed or appropriately reconciled; no silently lost message. Copy MUST leave the source intact.
- **FLD-006** — Cross-mailbox move/copy MUST require explicit source/destination identity, both relevant grants, a policy allowing transfer and disclosure of consequences. It MUST NOT preserve any send-as authority merely by transferring original message content. Default deny across confidentiality boundaries until configured.
- **FLD-007** — Delete MUST ordinarily move mail to its mapped Trash folder rather than immediately erase it. Restore MUST return to an appropriate authorised folder where feasible, allowing destination selection when the historical folder is unavailable.
- **FLD-008** — Permanent removal, empty Trash and bulk deletion MUST be separate deliberate operations with clear count/scope, stronger authorisation, confirmation and applicable retention/hold enforcement. A bulk delete MUST NOT implicitly purge messages elsewhere or delete other users' private drafts.
- **FLD-009** — Mark as Junk / Not Junk MUST move or mark appropriately under policy. If integration supports spam-learning feedback, users SHOULD be informed whether the operation provides such feedback. Junk status is not a guarantee of safety or maliciousness.
- **FLD-010** — Archive MUST keep messages available in the mailbox's intended archive, preserving permitted state and searchability. It MUST NOT mean deletion or cross-mailbox transfer.
- **FLD-011** — Users MUST be able to mark read/unread and flag/unflag one or multiple messages where permitted. Categories SHOULD support meaningful user-visible labels; category definitions and applied labels MUST distinguish personal and shared visibility.
- **FLD-012** — Drag/drop SHOULD support safe mail organisation, with visible destination and explicit cross-boundary confirmation if allowed; equivalent non-drag controls MUST exist. A failed move/copy MUST show a recoverable result and not silently alter unrelated messages.
- **FLD-013** — Duplicate detection MAY assist users; identical subject/body/Message-ID alone MUST NOT justify deletion, combining separate mailbox deliveries or collapsing distinct original-recipient metadata.
- **FLD-014** — Mailbox and folder removal policies MUST be distinguished from deletion of a user account or removal of a UI favourite. Destructive administrative storage operations require their own controlled workflow.
- **FLD-015** — User-created filtering or rules SHOULD be managed in a separate authorised settings area with explicit scope, priority, enable/disable, action preview and conflict handling. The baseline MUST NOT promise server-side filters not supported by the mail infrastructure. Automatic forwarding to external addresses and irreversible rules MUST be disabled by default and subject to explicit approval and audit. Rules must never grant sender rights or bypass security screening.

## 14. Search, sorting and conversation retrieval

- **SRCH-001** — Search MUST be available from the main workspace, with clear scope selection: current folder, current mailbox and all mailboxes the user can read (explicit aggregate scope). Default SHOULD be current mailbox or folder, visibly indicated.
- **SRCH-002** — Search MUST support at least text in subject, sender address/name, visible recipients, date/date range, unread status, flagged status and attachment presence; body search MUST be supported for searchable permitted content, with limitations clearly stated. Catch-all search MUST support trusted original-recipient addresses and identify when provenance is unavailable.
- **SRCH-003** — Users SHOULD be able to combine criteria using an understandable advanced search interface, e.g. sender + time range + attachment presence.
- **SRCH-004** — Results MUST clearly identify source mailbox/folder, especially in multi-mailbox results. Opening, replying to, moving or deleting a result MUST act on its actual authorised original context rather than the currently visible mailbox root.
- **SRCH-005** — Search authorization MUST apply before result display, counts, highlights, previews, suggestions and subsequent retrieval. Search indexes, partial results, cached results and asynchronously completed searches MUST NOT expose revoked or ungranted content.
- **SRCH-006** — Search MUST support pagination/progressive retrieval and safe sorting without loading an entire large mailbox into the browser. Show when results are partial, delayed, interrupted or limited by unavailable mailboxes.
- **SRCH-007** — Users SHOULD be able to cancel a long-running search and return to a previous folder/list. Results MUST NOT unexpectedly change the From identity used for subsequent actions.
- **SRCH-008** — Search input MUST be treated as untrusted, not commands; resource-intensive queries MUST be bounded and authorised. Any optional attachment-content indexing MUST respect attachment policy, encryption availability, privacy and access changes.
- **SRCH-009** — Recent searches/saved search definitions SHOULD be private per user by default and clearable. Saved views MUST NOT grant access to mail after a permission is removed.
- **SRCH-010** — Sorting by message date, sender, subject and relevant flags MUST be predictable and stable enough to retain the selected item; user-visible arrival of new items MUST NOT cause operations on a newly selected or wrong message.

## 15. Attachments and inline content

- **ATT-001** — Received attachment lists MUST show safe file name, size when known, media/type indication, scan status and available actions. Names and sender-supplied type declarations are not trusted.
- **ATT-002** — Attachment download/preview MUST require active authorisation for the containing message and relevant operation every time. A guessed, copied, stale or cached URL MUST NOT grant another user access.
- **ATT-003** — Incoming and outgoing attachments MUST be evaluated under administrator-defined size, format, malware and content policy before preview, ordinary download or submission. The product MUST distinguish allowed, scanning/pending, blocked, unscannable and failed states and prevent unsafe action while security verdict is indeterminate.
- **ATT-004** — Executables, active documents/macros, content-type mismatches, encrypted archives that cannot be inspected, nested archives and other high-risk or unsupported formats MUST be subject to safe handling and policy controls. Default handling SHOULD block or quarantine files that cannot be safely assessed; no automatic execution/extraction/opening.
- **ATT-005** — Size, decompression, nesting, processing-time and resource limits MUST prevent malicious or malformed content from exhausting the service. Failure MUST NOT expose other users' data or crash unrelated mailbox operations.
- **ATT-006** — Only specifically supported safe preview formats MAY render in the web app, with protections against script, external requests, unsafe embedded links, active metadata and application-origin access. Unsupported previews MUST show a safe alternative, conditional on download policy.
- **ATT-007** — File upload MUST support a file chooser and SHOULD support drag/drop. The UI MUST show upload progress, limits, scan status, cancellation and validation errors. A partially uploaded or blocked attachment MUST NOT be silently omitted from an otherwise sent email.
- **ATT-008** — Users MUST be able to remove attachments from drafts without deleting attachment content from original messages or other drafts. Uploads and temporary resources MUST remain scoped to the uploading user/draft and expire according to policy.
- **ATT-009** — Attachment forwarding MUST preserve intended content and apply the same permission and screening requirements as new uploads and restricted data transfer.
- **ATT-010** — Save-all/attachment download bundles MAY be offered if each component is permitted, safely named and bounded; unknown or blocked items MUST not be included silently.
- **ATT-011** — Downloads MUST have safe names and disposition; path-like names, misleading extensions and embedded HTML MUST NOT cause unintended navigation, execution or writes outside controlled locations. The browser/user controls their subsequent handling of saved files; the app MUST NOT imply they are guaranteed harmless.
- **ATT-012** — Administrators MAY expose a quarantine workflow, but release MUST be restricted, individually justified, re-evaluated and audited. A normal mailbox user's ability to view a message does not grant the right to bypass quarantined attachment policy.

## 16. Synchronisation, concurrency and failure handling

- **SYNC-001** — The client MUST make current mail state available without requiring a new sign-in or manual full reload for each incoming message. New mail, unread counts, folder changes and supported flags SHOULD update promptly and consistently with backend changes.
- **SYNC-002** — Dovecot/managed mailbox storage is the baseline authority for stored messages and supported mailbox/folder flags. Application-owned settings/workflow/draft/submission metadata have explicit ownership; externally observable behavior MUST reconcile the two without silently inventing state.
- **SYNC-003** — If an external enabled IMAP client changes messages or folders, the web client MUST reflect those changes after synchronisation. It MUST NOT overwrite newer external changes blindly or claim that unsupported external actions were performed by a named web user.
- **SYNC-004** — Operations MUST target stable message/folder instances, not a mutable list row number, subject or Message-ID alone. If backend identifiers or folder generation change, the system MUST invalidate stale references and re-establish correspondence before mutations. Never re-target stale operations to a different message.
- **SYNC-005** — When a message disappears, moves, is modified or access is revoked while open, the system MUST present an appropriate state and avoid operating on outdated references. It MUST NOT silently apply an operation to a replacement message or leak stale metadata.
- **SYNC-006** — The application MUST detect and communicate unavailable, reconnecting, synchronising and stale mailbox states. Users MUST know whether a view/action reflects confirmed backend state. Existing authorised server-side retained data MAY be shown as stale only where security policy permits and authorisation remains enforceable.
- **SYNC-007** — Refresh/reconnect MUST NOT duplicate messages, re-send mail, apply queued destructive operations without validation, or overwrite newer content. Retry behavior MUST distinguish read-only/idempotent requests from uncertain mutations and transport submissions.
- **SYNC-008** — Two members changing shared message flags/categories or moving a message MUST receive an accurate result, with conflict feedback where intent cannot safely be merged. When a destructive action conflicts with another user's action, the system MUST stop/reconcile rather than delete a different target.
- **SYNC-009** — Bulk operations and interrupted multi-step operations MUST report successful, failed, conflicted and unknown outcomes as appropriate, with safe follow-up options. Rollback SHOULD occur where supported and safe; the app MUST NOT promise atomic backend operations where unavailable.
- **SYNC-010** — Backend timeouts, connection loss, mailbox quota errors, invalid credentials, unavailable special folders and capability limitations MUST be handled per affected mailbox with safe messages. Credentials MUST NOT be solicited from unrelated users to recover a shared connection.
- **SYNC-011** — The app MUST prevent loss of already saved drafts when opening another tab, navigating or experiencing a short backend outage. Unsaved changes MUST be clearly indicated. Full offline mailbox access is not required; if the web service is unreachable, the system MUST NOT pretend operations were saved or sent.
- **SYNC-012** — The system MUST protect mailbox state from accidental duplicate external delivery representation, while preserving distinct actual deliveries. Deduplication MUST not merge access scopes or original-recipient lists.
- **SYNC-013** — Any subscription, near-real-time update or notification MUST terminate or reauthorise when access/session changes. Stale browser state MUST NOT establish entitlement to subsequent data.
- **SYNC-014** — Reconciliation after restart MUST recover persisted submission, draft and mutation statuses and resolve or expose uncertainty; it MUST NOT silently discard an outstanding accepted send or repeat an ambiguous send.

## 17. Contacts, user settings and notifications

- **PREF-001** — The user SHOULD be able to maintain personal contacts with display name and one or more email addresses, search them during composition, and edit/remove them. Shared contacts or directory entries, if supported, MUST be a separate permission-controlled view.
- **PREF-002** — The system SHOULD maintain user-private recent recipient suggestions with a means to remove unwanted entries. Automatic contact creation MUST NOT grant sender identity permission or trust external resources.
- **PREF-003** — The user MUST be able to configure accessible visual settings, reading-pane preferences, folder favourites, default eligible identity, message list sorting/filter preferences, time zone and notification preferences subject to policy.
- **PREF-004** — Identity-specific signatures SHOULD support safe rich text, plain text and default selection based on new mail/reply/forward. Shared or organisation-controlled signatures MUST visibly distinguish what the user may edit.
- **PREF-005** — New mail notifications SHOULD be configurable per mailbox; default notification content MUST minimise disclosure (e.g. "New mail in shared mailbox" without message body). Permission/request for browser or desktop notifications MUST be explicit.
- **PREF-006** — Notifications MUST cease when session or relevant mailbox grant ends. They MUST NOT display restricted message details on a shared screen or expose mailbox membership to another signed-in user.
- **PREF-007** — A user MUST be able to select an authorised landing mailbox/folder. Upon loss of access, use a safe authorised fallback and indicate the previous view is unavailable.
- **PREF-008** — Settings MUST distinguish user preferences from mandatory administrator policies. Users MUST NOT be able to opt out of required MFA, security screening, access checks, audit, retention or domain sender restrictions.
- **PREF-009** — Preview/loading remote content permission, if available, MUST be explicit and limited; trusting an address for convenience MUST NOT override anti-phishing checks or cause all message resources to be fetched automatically.

## 18. Administration and operations

- **ADM-001** — The administrator MUST be able to create, invite, enable, suspend and deprovision user accounts; grant/revoke appropriate roles; initiate approved recovery; and review security-relevant account status without retrieving user secrets.
- **ADM-002** — An authorised administrator MUST configure logical mailbox roots, labels, storage mappings, type, primary address, shared status, special folders and authorised user/group assignments; validate the configuration without displaying unnecessary message content.
- **ADM-003** — The administrator MUST configure and test fixed identities, approved domains, catch-all mappings, allowed derived-sender policies, reserved exclusions, permitted contexts, and outbound limits. Policy changes MUST be audited; invalid or overlapping grants MUST be detectable before activation.
- **ADM-004** — Mail routing configuration ownership MUST be clear: Postfix/Dovecot or the mail-system operator controls actual inbound delivery and routing unless an approved administrative integration changes it. The client MUST NOT represent a UI alias as an active receiving route before confirmation.
- **ADM-005** — Mailbox connection settings and backend credentials MUST be configurable only by authorised administrators, tested safely and stored/protected as secrets. The UI MUST mask secrets after entry and support credential rotation without exposing them to end users.
- **ADM-006** — Connection destinations MUST be administrator-approved. Arbitrary user-supplied SMTP/IMAP server endpoints MUST NOT be contacted by the server by default. Validation MUST not enable internal network probing or credential disclosure.
- **ADM-007** — The admin MUST be able to manage enabling/disabling capabilities, attachment limits and policy, retention/holds, cross-mailbox transfer rules, session limits, mail submission limits, quarantine roles and other security settings defined here. Changes MUST be validated and audit logged.
- **ADM-008** — Administrators MUST receive safe operational indicators for service availability, mailbox connection failures, queue/pending submission anomalies, scanning problems, failed Sent filing, storage/quota issues and repeated abuse. Health/diagnostic screens MUST not expose credentials, message bodies or private metadata unnecessarily.
- **ADM-009** — Privileged operations MUST distinguish routine administration from exceptional access to mail content. Exceptional access, if permitted, MUST be narrowly scoped, time-limited, justified, separately authorised and audited; no hidden permanent read-all access.
- **ADM-010** — Administrators MUST be able to inspect and revoke active user sessions, review effective grants, review identity policy and identify which user performed a shared mailbox action using restricted audit access. Normal operational users MUST NOT access global administrative data.
- **ADM-011** — The operator MUST be able to diagnose and recover failed operations using a safe correlation reference and authorised logs. Recovery tooling MUST NOT automatically resend uncertain submissions, change identities or ignore retention/access policy.
- **ADM-012** — Destructive administration (deleting a mailbox or user data, bulk revocation, policy weakening or purges) MUST show explicit impact and require appropriate elevated verification and confirmation. Proposed higher-risk actions SHOULD require independent approval.
- **ADM-013** — A newly configured mailbox MUST not become accessible to any end user until mapping, authorisation, send policy and relevant trusted-provenance behavior have been validated. A catch-all identity feature MUST remain disabled for a mailbox failing provenance checks.
- **ADM-014** — Users MUST have a clear support/reporting mechanism for phishing, unexpected delivery identities, access problems and suspected abuse. Report handling MUST preserve relevant evidence under controlled visibility without automatically resending suspicious content externally.
- **ADM-015** — The product MUST distinguish retiring a user, removing a mailbox grant, disabling a logical mailbox and deleting actual mail storage. Each action has distinct effects and confirmations. Deprovisioning MUST not erase shared mail or disturb other users' access.

## 19. Cross-cutting cybersecurity, privacy and resilience requirements

Security is a functional release requirement, not a post-development activity. Every email body, header, attachment, address, folder name, external URL and user-supplied value may be hostile. Every browser request may be altered. Membership in the managed domain does not establish message trust or user authorisation.

### 19.1 Assets and threat expectations

| Assets / boundary | Representative threat | Required behavior |
|---|---|---|
| Application accounts and sessions | Password attacks, stolen session, phishing, recovery abuse | MFA, safe recovery, expiry/revocation, abuse detection; AUTH and SEC. |
| Private and shared mailbox boundaries | Guessing object IDs, privilege escalation, malicious colleague | Scoped grants checked every operation, controlled sharing, data minimisation; ACL. |
| Catch-all original recipient and sending rights | Forged To or routing headers, abuse of a valid domain, reserved-address impersonation | Trusted delivery provenance and limited identity policy; IDN. |
| Email and MIME content | Executable HTML, malicious links, tracking, deceptive rendered content, malformed parser input | Inert/safe display, no automatic external loads, safe links and limits; READ, SEC. |
| Attachments and upload/download endpoints | Malware, active document handling, DoS, unauthorised file retrieval | Policy, scanning, authorisation, safe previews and bounds; ATT. |
| Search, notifications and caches | Cross-user metadata leakage; stale access after removal | Scope every output and invalidate/re-authorise; SRCH, SYNC, SEC. |
| SMTP submission | Open relay, spoofed identity, unintended recipients, duplicate send, header abuse | Final identity/recipient checks, limits, truthful status and audit; SND, IDN. |
| Service-to-service access | Backend credential exposure, unsafe internal network request, fake service | Secure service authentication, trust validation and approved destinations; SEC. |
| Privileged administration and audit | Silent abuse, log tampering, privacy exposure | Segregated/scoped privileges, strong verification, restricted audit; ADM, AUD. |
| Availability and recovery | Resource exhaustion, ransomware, failed storage, incorrect restore | Resource controls, protected backups, recovery checks and safe reconciliation; SEC, RES. |

### 19.2 Security requirements

- **SEC-001 — Secure defaults.** All new users, mailboxes, identities, integrations and external content features MUST start with the least access needed; dangerous capabilities MUST require deliberate approved configuration. No public access to mailbox operations, previews, downloads, diagnostics or admin resources.
- **SEC-002 — Transport confidentiality.** Browser and mail-service traffic carrying credentials, sensitive metadata or content MUST be encrypted in transit and peers authenticated with appropriate certificate/trust checks. The software MUST refuse unsafe downgrade or failed trust validation rather than silently retry in cleartext. Approved internal exceptions, if any, require a separate risk justification and cannot expose secrets to unauthorised parties.
- **SEC-003 — Sensitive data at rest.** Mail data under product control, retained drafts, attachment staging, caches, credentials, audit stores and backups MUST receive appropriate encryption and access protection per sensitivity. Backend protections for Dovecot and transport queues are deployment dependencies to be verified; encrypted transport does not make ordinary Internet email end-to-end encrypted.
- **SEC-004 — Secret handling.** Backend service credentials, encryption material, recovery material and other secrets MUST be stored securely, scoped, rotated and protected from ordinary UI/API responses, frontend configuration, source code, mail content, crash dumps and diagnostics. Operators MUST be able to revoke/rotate them with controlled recovery.
- **SEC-005 — Browser session protection.** Authentication state and sensitive responses MUST be protected from cross-site request forgery, cross-origin misuse, script access where appropriate, clickjacking, fixation and insecure ambient browser persistence. Sensitive content MUST NOT be cached by intermediary/public caches or accessible after logout through application-controlled browser caching.
- **SEC-006 — Untrusted input.** All externally supplied values must remain data, not executed commands or trusted instructions, throughout parsing, rendering, storage, search, mail submission, auditing and export. Reject or safely normalise malformed structures and unsafe header values, protecting against injection, request forgery, path traversal and parser abuse.
- **SEC-007 — Output isolation.** Email subjects, names, addresses, folders, bodies, attachment labels, contact names, admin inputs, previews and error/notification content MUST render safely. User-supplied rich markup MUST not gain application privileges or execute code. Content isolation and security policy must prevent reliance on a single easily bypassed defence.
- **SEC-008 — No unwanted actions.** Loading, scrolling, selecting, previewing, searching or printing a message MUST NOT automatically send mail, acknowledge a read receipt, open an external destination, navigate the main application, modify unauthorised state or post to an external service.
- **SEC-009 — Phishing awareness.** The interface MUST make actual sender and link destinations inspectable, distinguish display names from addresses and indicate suspicious authentication results, external origins or relevant conflicts using safe, accessible signals. Positive authentication results MUST NOT be described as proof a message is harmless.
- **SEC-010 — External resource privacy.** Block all automatic external content loads by default. Any optional approved exception MUST prevent hidden cross-user disclosures, uncontrolled requests and credential forwarding; clearly warn that loading can communicate user/network information or message interaction to remote parties. Third-party content MUST NOT access application session state.
- **SEC-011 — Network destination restrictions.** Message-controlled URLs, attachments, image proxies, import/export and connection tests MUST NOT allow unapproved server-side requests to internal/private/link-local services, metadata services or arbitrary protocols. Approved network destinations and redirects MUST be validated, including resolution changes, and requests MUST be limited and auditable as appropriate.
- **SEC-012 — Link handling.** The user MUST initiate navigation to a permitted external link. Block unsafe URL schemes and misleading/known unsafe destinations according to policy; do not transmit protected mailbox context in referring data or leak credentials/tokens. Link checks MUST NOT silently fetch message-specific tracking links or expose private data without approved policy.
- **SEC-013 — Attachment confinement.** Attachments and imported mail files MUST NEVER run with application privileges. Scan and limit them, preserve appropriate original content under access control, and enforce file action policy as section 15 defines.
- **SEC-014 — Privilege and isolation.** Global roles, mailbox membership, sender permissions and audit access MUST be enforced independently where required. Inadequate backend ACLs or broad technical service credentials MUST NOT justify weakened user-level isolation. Security failure or unknown grant state MUST deny sensitive actions.
- **SEC-015 — Abuse and exhaustion controls.** Limit failed sign-ins, sends, recipients, attachments, upload rates, costly searches, parsing complexity, pending requests and other resource abuse. Apply quotas and throttling fairly across users/mailboxes and report meaningful safe status without revealing precise abuse-sensitive operational internals unnecessarily.
- **SEC-016 — Anti-spam and inbound authenticity.** Integrate with authorised mail service filtering and trusted authentication verdicts where available. Distinguish trusted local results from attacker-supplied header lookalikes; unknown results must not be portrayed as verified. Make suspicious content reportable. Do not make the app an unapproved mail-relay or anti-spam bypass.
- **SEC-017 — Data minimisation.** Protect message contents, recipients, identity provenance, filenames, search history, contacts, notification content and diagnostics as potentially sensitive. Collect and retain only the information needed for approved product, security and legal/operational purposes. No third-party tracking/analytics containing mail data by default.
- **SEC-018 — Restricted diagnostics.** Standard UI errors MUST NOT reveal stack traces, backend credentials, implementation details, internal hostnames, other users' objects or raw exception content. Restricted operational diagnostics MUST scrub secrets and sensitive data, prevent log injection and enforce access control.
- **SEC-019 — Reporting and response.** An authorised operator MUST be able to identify, contain and investigate suspected account compromise (disable user, revoke sessions/identities, stop pending sends, restrict mailbox access), while preserving appropriate audit evidence. Users MUST have a mechanism to report anomalies.
- **SEC-020 — Dependencies and maintenance.** The delivered product MUST use security-supported platform/components, track known vulnerabilities, maintain security updates and have a documented secure release and remediation process. Releases MUST NOT knowingly introduce unresolved critical/high-impact vulnerabilities; findings require risk-based triage and retest.
- **SEC-021 — Safe integrations.** Any optional external integration, AI processing, link reputation service, malware scanner or telemetry MUST be explicitly assessed and authorised, with least privilege, controlled data disclosure, retention and opt-out where applicable. Mail content MUST NOT be sent to an external service by default or interpreted as instructions to an automation agent.
- **SEC-022 — Privacy-preserving recovery.** Restored data, search caches, imported metadata and backups MUST maintain access boundaries and retention, including revoked accounts and identity policy. Restore MUST NOT automatically revive withdrawn grants, send queued drafts or expose previously removed data.
- **SEC-023 — Sensitive actions.** Permanent deletion, exports, changes to sender policy and other high-risk operations MUST require explicit intent and current authorisation; require recent authentication/independent approval where risk policy dictates.
- **SEC-024 — Secure failures.** If authentication, authorisation, required scanning, trusted delivery provenance, secure transport or essential policy services are unavailable, affected sensitive operations MUST fail closed. Continue unrelated safe actions where possible and report recoverable status.
- **SEC-025 — Data separation beyond screens.** User separation MUST apply to all retained and derived data, background tasks, attachments/files, indexing, server-side and browser caches, exports, notification streams, operational tooling and restored environments. No implicit multi-tenant isolation claim: if separate organisations are later supported, introduce and verify an explicit additional organisational boundary.
- **SEC-026 — Confidential composition.** Rich-text editing, autocomplete, spell checking, clipboard processing and drafting features MUST avoid unauthorised off-device disclosure by application integrations. If third-party processing is introduced, it requires approved policy and clear consent/notice as applicable. Browser/OS-level behavior beyond the application's control MUST be documented.
- **SEC-027 — Trusted administration.** Changes to approved service endpoints, routing metadata trust, catch-all sender domains or exclusions, encryption/security settings and privileged roles MUST require strong authentication and appropriate change review/auditing. No security weakening through ordinary user settings.
- **SEC-028 — Revocation race.** Sensitive long-running operations MUST revalidate permissions at meaningful protected boundaries, notably content retrieval, export completion, send handoff and destructive commit. The client MUST stop future authorised retrieval following revocation, while acknowledging data already transmitted cannot be recalled.
- **SEC-029 — Security policy precedence.** User convenience actions, archived message metadata, administrator-created aliases, imported data and safe-looking display names MUST NOT override an explicit denial or mandatory security policy.

### 19.3 Audit and accountability

- **AUD-001** — The system MUST create protected audit events for authentication success/failure, session revocation, MFA/recovery changes, user/role/grant changes, mailbox/identity-policy administration, sensitive content access/export as defined by policy, shared handling and mail actions, attachment blocks/releases, submission attempts/outcomes, destructive actions and security failures.
- **AUD-002** — Each event MUST include sufficient information to correlate acting user or system process, action, authorised context, mailbox/identity target where appropriate, timestamp, outcome and reason/correlation reference. Actual actors MUST be distinguishable even when sharing a From address.
- **AUD-003** — Audit events MUST be protected from routine users and unauthorised alteration or deletion, and security reviewers MUST be able to detect relevant gaps/tampering. Ordinary mail deletion MUST NOT erase required accountability records.
- **AUD-004** — Audit MUST minimise message contents; never log passwords, tokens, secrets, attachments or mail bodies as ordinary event data. Addresses, subjects and IP/device information MUST be included only where justified and appropriately restricted. The internal audit record of a derived sender must not leak to the external message.
- **AUD-005** — Only entitled roles MUST be able to search or export audit records, with filters and clear time range/scoping. Audit review/export MUST itself be accountable.
- **AUD-006** — Clock/time semantics MUST allow reliable correlation, with consistent stored event time and user-local presentation when appropriate. Distinguish server-observed time from message header time.
- **AUD-007** — Auditing MUST cover failed or denied sensitive attempts without disclosing the protected target's data in client responses. If mandatory security events cannot be safely recorded, affected high-risk actions MUST fail closed or follow an explicitly approved resilient auditing policy.

## 20. Data lifecycle, backup, restoration and operational qualities

### 20.1 Data lifecycle and recovery

- **RES-001** — The application MUST enforce documented retention and deletion policies for user settings, mailbox/application data, drafts, staging uploads, Sent/submission records, derived search data, audit data and backups, including different periods where appropriate.
- **RES-002** — Users MUST understand the distinction between moving to Trash, permanent removal from active storage and expiry from backups. The UI MUST NOT imply immediate complete removal from all recovery media unless verified.
- **RES-003** — A preservation hold or equivalent mandatory retention restriction MUST take precedence over user deletion, automatic purges, rules or administrative convenience. Where data is hidden or logically removed, applicable retention must continue under controlled access.
- **RES-004** — Mailbox storage and application-managed information MUST be recoverable within approved recovery objectives. The operator MUST know which data is held by Postfix/Dovecot, which by the web application, and which dependencies are necessary to restore identity-correct operation.
- **RES-005** — Backups MUST be access-restricted, encrypted appropriately, protected against unauthorised modification/destruction and tested through representative restore exercises. Restore MUST preserve mailboxes, access policies, identity provenance, relevant flags, app settings and required audit/status records.
- **RES-006** — Recovery MUST reconcile previously accepted and uncertain SMTP submissions, backend state and restored application metadata without automatically repeating mail or destructive operations. Restored credentials/grants MUST be validated against current entitlement.
- **RES-007** — User-facing recoverable deletion and quota behavior MUST be distinguished from operator-assisted restore. Recovery access MUST be explicit and audited; users MUST NOT gain access to other mailboxes or older revoked data through restore.
- **RES-008** — Administrators MUST be able to assess the mail system's dependency health and determine which mailboxes/functions are down. Service degradation SHOULD isolate independent failures.
- **RES-009** — Any export/import of messages MUST be permission-controlled, with clear destination/scope, safe format handling, security checks and audit. Imported files MUST NOT gain trusted pre-routing provenance or sender rights solely from their headers. Baseline SHOULD support permitted individual original-message export; bulk export is controlled separately and MAY be deferred.
- **RES-010** — The product MUST provide documented recovery and incident procedures at operational handover. Data repair MUST never be presented as an unrestricted admin bypass for content access.
- **RES-011** — Product support materials MUST accurately state that third-party recipients, external mail servers, user downloads and backups can retain copies beyond application control; the app cannot guarantee recall or deletion throughout the Internet.

### 20.2 Proposed measurable quality targets

These are proposed acceptance envelopes, not facts about the current infrastructure. Confirm expected user counts, storage, network, workload, cost and backend capabilities before approval. Performance tests must specify the environment, time range, data volume and cache condition, and run with security controls enabled.

| ID | Desired criterion and test |
|---|---|
| QLT-001 | **Responsiveness:** under an agreed reference load, at least 95% of ordinary mailbox/folder/list transitions after sign-in SHOULD present usable initial data within 2 seconds; normal message body opens SHOULD do so within 2 seconds excluding unusually large/slow retrieval. If loading takes longer, show feedback and allow safe cancellation. |
| QLT-002 | **Mail updates:** where backend connectivity is healthy, new mail/changed shared flags SHOULD appear in an active mailbox view within 10 seconds of availability to the integration in at least 95% of measured cases. Degraded periods must be visibly indicated. External mailbox delivery timing is outside the app's direct control. |
| QLT-003 | **Search:** a scoped ordinary metadata search SHOULD provide initial results within 3 seconds at p95 in the reference workload; body searches over larger stores may take longer with progress/partial status. Search performance never justifies incorrect access filtering. |
| QLT-004 | **Drafts:** a routine edit SHOULD be durably autosaved within 10 seconds of the last relevant change in a healthy connection; progress/failure must be observable. Test re-opening after closing a browser tab and after a service restart. |
| QLT-005 | **Reference workload:** proposed initial test environment: 20 concurrent authenticated users, up to 10 authorised mailboxes per user, at least one shared mailbox with 10 concurrent members, a mailbox containing 100,000 messages, representative realistic MIME/attachment sizes, nested folders and active delivery/flag changes. These are test conditions to confirm, not supported capacity promises. |
| QLT-006 | **Availability:** proposed 99.9% monthly availability target for core web mail operations under an agreed service boundary and measurement method, with documented dependency/maintenance treatment. Track application availability and mail backend dependency availability separately. |
| QLT-007 | **Recovery:** proposed end-to-end RPO (maximum tolerable data loss) of 24 hours and RTO (maximum tolerable restoration time) of 4 hours for a defined serious incident. Confirm separate objectives for mail store, audit, drafting and submission state according to risk; do not claim zero-loss recovery without proof. |
| QLT-008 | **Session security:** proposed default idle expiry of 30 minutes and absolute expiry of 12 hours, shorter for privileged sessions or high-risk environments. These are policy choices; require explicit baseline approval and test expiry, logout and revocation. |
| QLT-009 | **Accessibility:** MUST meet WCAG 2.2 Level AA for core application UI, including keyboard operation, visible focus, state conveyed without colour alone, accessible names, readable contrast, zoom/reflow, and accessible errors/updates. Untrusted email body content may itself be inaccessible; the client must provide a safe plain-text/accessibility alternative when feasible. |
| QLT-010 | **Browser support:** MUST declare and test a supported matrix of maintained mainstream browser versions (desktop Edge, Chrome, Firefox and Safari proposed). Do not support end-of-life browsers by weakening security. |
| QLT-011 | **Large mail and limits:** MUST publish and enforce configured maximum message/attachment sizes, per-user storage/quota behavior, recipient limits and bounded load/search operations consistent with the mail service. Defaults remain an administrator-reviewed policy decision rather than arbitrary product limits. |
| QLT-012 | **Integrity:** zero known cases of actions against the wrong message/mailbox, silent use of another identity, unreported accidental duplicate SMTP submissions, permission bypass or false successful send in release acceptance scenarios. Unknown transport outcomes must be honestly surfaced. |
| QLT-013 | **Revocation:** every subsequent protected access after revocation MUST deny as applicable; active-update paths SHOULD reflect revocation within 5 seconds in the reference workload, without continuing to return newly requested protected content. Prior downloads cannot be recalled. |
| QLT-014 | **Sustained operation:** SHOULD tolerate at least a representative 24-hour mixed workload without growing uncontrolled pending operations or degrading isolation. Test restarts, unavailable dependencies, quota exhaustion and recovery. |

## 21. Security verification and release acceptance strategy

- **VER-001** — Before a production release, create and maintain a threat model mapping mailbox, identity, message content, transport, admin, search, attachment, browser, integration and recovery boundaries to threats and mitigations. Conduct security design review before implementation compromises become entrenched.
- **VER-002** — Proposed verification baseline: OWASP ASVS 5.0.0 Level 2 (or the approved current stable equivalent at implementation), plus identified high-assurance controls relevant to mail content handling, privileged functions, secrets, data isolation and auditing. Architecture and test plans must document applicable control coverage and evidence rather than claim certification automatically.
- **VER-003** — Test authorisation positively and negatively for each feature and role. Include direct requests, manipulated resource references, suppressed UI checks, multi-tab sessions, stale grants, asynchronous callbacks, file access, search counts/suggestions, exports and concurrent changes.
- **VER-004** — Test hostile email content, malformed MIME/message headers, fake recipient-provenance fields, external content tracking, unsafe URL handling, phishing signals, resource exhaustion and attachment policies using controlled fixtures. Verify that viewing content never acts as a trusted command or produces unapproved network traffic.
- **VER-005** — Validate account recovery, MFA, session rotation/expiry, logout, cross-user browser state, cross-site/cross-origin defenses, privileged-operation verification, transport trust and policy failure behavior.
- **VER-006** — Test mail interoperability in representative Postfix/Dovecot configurations using real deliveries and submissions, aliases, catch-all rewrites, multiple recipients, Bcc, external client state changes and failure conditions. Test actual received outbound From/Reply-To and recipient visibility, not only composer labels.
- **VER-007** — Test submission failures before acceptance, after acceptance, timeout/unknown result, partial recipients, duplicate clicks, Sent-copy filing failure, permission revocation and recovery. Ensure no re-send on uncertain outcomes by default.
- **VER-008** — Test backup/restore and revocation continuity in a safe environment. Verify restored information does not reintroduce unauthorised access or automatically submit prior mail, and that intended metadata survives.
- **VER-009** — Conduct code, dependency, configuration and application security reviews and independent penetration testing appropriate to risk before production. These are required assurance activities; the techniques/toolchains belong to the security/technical specifications.
- **VER-010** — Production readiness MUST require no unresolved critical/high security findings affecting baseline requirements, successful functional acceptance evidence, documented known limitations, supported components, security monitoring readiness and product-owner/security-reviewer approval. Lower-severity risk exceptions require documented scope, owner, mitigation and deadline.
- **VER-011** — Every mandatory requirement MUST map to one or more test cases or explicitly documented inspection/evidence criteria in later test specifications. Changes to requirements and exceptions MUST be versioned, approved and traceable.
- **VER-012** — Test data must be synthetic or properly authorised/minimised; realistic tests MUST NOT expose production mail content, credentials or private addresses without explicit controls.

## 22. Boundary with Postfix and Dovecot; potential replacement

### 22.1 Baseline functional integration contract

```text
Inbound:   Internet mail --> Postfix routing/delivery --> managed mail store (Dovecot environment)
                                                                          |
                                                                          | IMAP + trusted recipient information
                                                                          v
Browser (Vue.js) <---- web application / user auth / functional policies (.NET) ----> SMTP submission (Postfix)
                                                                          |
                                                                          +---- authorised Sent filing / mailbox operations
```

This is a conceptual responsibility diagram only; it does not prescribe process topology, APIs, storage, protocol extension choices or implementation architecture.

- **INT-001** — The web application MUST retrieve and manage authorised mailbox messages/folders and applicable state through the managed IMAP service for baseline deployment, and submit outbound mail through managed SMTP. Users MUST not require a browser direct connection to mail backend ports or exposure of backend credentials.
- **INT-002** — The architecture stage MUST inventory Postfix/Dovecot versions, enabled protocols/features, namespaces, access policies, authentication, local delivery, routing, alias/catch-all rules, special folders, mailbox flags, quotas, sent archiving, filtering, spam/attachment security, and current clients relevant to these functional requirements.
- **INT-003** — Integration MUST document which service is authoritative for inbox delivery, routing provenance, stored content, flags/folders, quotas, authentication verdicts, draft persistence, submission status, Sent folders, policies and audit, with clear failure/recovery ownership.
- **INT-004** — The system MUST support safe behavior despite variations in supported IMAP/SMTP capabilities. For essential operations, validate necessary capabilities and configuration before production. Unsupported optional features must be unavailable or explained; essential requirements are not satisfied merely by showing a UI control.
- **INT-005** — The deployment MUST establish trusted delivery provenance before claiming automatic catch-all/alias From selection. Validate actual routing and storage behavior on live representative test mail, including injectable header lookalikes and Bcc.
- **INT-006** — External standard mail clients MAY continue using authorised Dovecot access if retained by organisational policy. Web-only access restrictions must not be represented as service-wide controls unless backend/other client paths are also governed consistently. Shared/private-draft semantics and sender policies require particular review.
- **INT-007** — Incoming mail continues to be accepted/routed/delivered by the mail environment; incoming mail does not depend on a user being signed in or the browser being open. Application outage SHOULD NOT unnecessarily block underlying mail receipt or existing approved client access.
- **INT-008** — SMTP service acceptance is the baseline application-to-transport handoff. Transport queueing, delivery retries, DNS/domain authentication and Internet delivery are the mail operator's responsibilities; application status must not misrepresent them.

### 22.2 Optional future: replacing Dovecot

Replacing Dovecot is not the same as replacing an IMAP client. The proposed .NET web application can later take responsibility for mailbox access/storage, but Dovecot may currently provide additional capabilities (such as delivery, authentication, access control, quotas, filters, indexing, IMAP and migrations). The actual current responsibilities and other clients must be confirmed first.

**Architecture decision required:** choose between retaining Dovecot; replacing storage/access for this web application only while deliberately discontinuing or separately supporting IMAP; or implementing/providing a secure compatible mail access service for existing IMAP clients. The user-facing functional contract remains the same.

If a future replacement is approved, the following expansion requirements become normative for that separate project:

- **REP-001** — Preserve ability to receive Postfix-delivered mail reliably without a signed-in browser, durable storage, delivery routing, aliases/catch-all behavior, and trusted pre-redirection recipient provenance.
- **REP-002** — Preserve separate mailbox data boundaries, personal/shared/delegated access, folder hierarchy, flags, drafts and Sent state, quotas/retention, and all reply identity rules from this specification.
- **REP-003** — Define and satisfy required local delivery, authentication, access methods, message-state consistency, filtering, search, notifications, backup, recovery, audit and operational monitoring; replace or deliberately retire each current Dovecot responsibility with evidence before cutover.
- **REP-004** — Determine if third-party IMAP (and any other current protocols) must remain supported. If yes, define standards-compliant interoperability, per-client authentication, permissions, folder semantics, concurrency and compatibility testing in a separate spec. If no, document loss of capability and approved alternatives before migration.
- **REP-005** — Plan and verify migration of message/folder state, access policy, identity mappings, drafts, provenance and required audit/submission records without data leakage/loss/duplicate delivery. Demonstrate rollback/reconciliation and confirm that inbound/outbound mail flow remains trustworthy.
- **REP-006** — Independently threat-model and security-review any newly exposed mail access or delivery services. A replacement MUST NOT expand network exposure, credential scope or attack surface without explicit security review.
- **REP-007** — Migration MUST not alter the default From rules, make private drafts visible, change shared Inbox semantics or silently substitute identities. Acceptance scenarios from this document apply after migration.

## 23. Functional acceptance scenarios

The following catalogue is a representative traceability seed for testers and AI agents, not an exhaustive test suite. The implementation agent must specify both success and denial paths for all mandatory requirements, and use actual verified delivery/SMTP behavior when exercising mail integration.

### 23.1 Reference test setup

- Managed domain: `mydomain.com`; external correspondent: `sender@example.net`.
- Alex: personal mailboxes A (`alex@mydomain.com`) and A2 (`orders@mydomain.com`), operator on shared Catch-all, fixed send rights for A/A2, qualifying derived reply permission for Catch-all except reserved addresses.
- Sam: separate personal mailbox S, operator on the same Catch-all and eligible derived reply permission, no access to A/A2.
- Riley: read-only access to shared Catch-all; no update, delete or send grant.
- Pat: application administrator, no ordinary mailbox content permission.
- Catch-all: `catchall@mydomain.com`; qualifying unknown address `xyz@mydomain.com`; reserved `security@mydomain.com`; fixed identity `sales@mydomain.com` available to Alex for a policy-approved context as needed.
- Where a scenario assumes a special grant or policy, the test explicitly configures it. Trusted provenance must be supplied by the test mail boundary, not forged message text.

### 23.2 Scenarios

| Test ID | Given / when | Then | Related requirements |
|---|---|---|---|
| T-001 | Alex signs in once with MFA. | A, A2 and Catch-all appear as separate roots; Sam's private mailbox is absent. Switching roots requires no mailbox login. | AUTH-001, AUTH-003, MBX-001, ACL-003 |
| T-002 | Sam signs in and an email arrives in Catch-all. | Alex and Sam see the shared delivery in the same shared Inbox; A/A2 remain inaccessible to Sam. | MBX-004, ACL-001 |
| T-003 | An authorised catch-all message is opened with a read-only grant (Riley). | Riley can read it but cannot alter shared read/flags, move, delete or reply using the shared identity without separate grants. No auto-mark write. | ACL-004, ACL-011, READ-008 |
| T-004 | Alex receives direct mail to A while viewing A2 search results, opens A's result and clicks Reply. | Reply From is alex@mydomain.com, not orders@mydomain.com; source mailbox is A. | IDN-020, SRCH-004 |
| T-005 | Sender sends mail to xyz routed into Catch-all; verified original recipient is xyz; Alex clicks Reply. | Draft shows From xyz, To sender, storage Catch-all. Submitted message actually uses xyz; Sent copy is in Catch-all Sent. | IDN-001, IDN-021, RPL-001, SND-017 |
| T-006 | Same as T-005, but visible To is unrelated and xyz received it via Bcc. | From xyz selected on trusted provenance; no unrelated blind recipients included in reply-all. | IDN-009, RPL-002 |
| T-007 | Sender inserts a forged To, X-Original-To or Delivered-To referring to security; genuine local recipient is xyz. | No security identity is derived. Verified xyz is eligible; conflicting untrusted metadata doesn't grant permissions. | IDN-002, IDN-003, IDN-013 |
| T-008 | Mail in Catch-all has no reliable original-recipient information. | Reply identity unresolved; choose an eligible fixed identity explicitly. Free-text/new derived xyz is not possible. | IDN-004, IDN-012, IDN-020 |
| T-009 | Two eligible local recipients are associated with a single Catch-all delivery. | Composer requires explicit choice; no silently picked identity. | IDN-005, IDN-020 |
| T-010 | Original local recipient is security, excluded by policy. | Alex cannot derive security From; fallback only to independently permitted identity or block sending. | IDN-013, IDN-015 |
| T-011 | Alex changes xyz From to independently permitted sales in an approved context. | From clearly updates, sent placement is validated, no unrelated data transfer; submitted visible From is sales. | IDN-022, IDN-023, SND-017 |
| T-012 | Alex attempts to change request fields to an unauthorised address or use xyz for an unrelated new message. | Authorisation denies; nothing submitted, no permanent identity created. | IDN-012, IDN-015, IDN-030 |
| T-013 | Alex saves a shared reply, then derived sender permission is revoked before send. | Reopening or sending shows unresolved identity; no submission until eligible choice and current access confirmed. | IDN-016, IDN-026, SND-001 |
| T-014 | Valid Reply-To differs from apparent From, with verified local recipient xyz. | Reply destination follows approved Reply-To behavior; outgoing From remains xyz. | RPL-001, RPL-003, IDN-021 |
| T-015 | Message has To/Cc including own aliases and several others; Reply All selected. | Own participating identities deduplicated, intended others remain visible/editable, no Bcc reconstructed. | RPL-002, CMP-006 |
| T-016 | Alex saves draft from Catch-all without sharing it. Sam opens Catch-all Drafts. | Sam cannot see Alex's private unfinished draft or draft attachments; Alex can recover it. | DRF-003, ACL-002 |
| T-017 | Alex successfully sends authorised catch-all reply in T-005. | Sam can see permitted shared Sent copy/answered state; audit identifies Alex; external message has no hidden acting-user info. | SND-007, SND-009, SND-018, AUD-002 |
| T-018 | Alex double-clicks Send or browser repeats same request. | One logical submission occurs, status reconciled, one intended Sent copy. | SND-003, SND-007 |
| T-019 | SMTP accepts mail but Sent filing fails. | User sees submitted / Sent pending; filing can be repaired without mailing again. | SND-008 |
| T-020 | SMTP connection fails when acceptance cannot be determined. | Status Outcome unknown, safe reconcile option; no automatic resend. | SND-004, SYNC-014 |
| T-021 | Definitively rejected SMTP submission, then user corrects problem. | Draft/status remains recoverable; user deliberately retries under current policy; no false success. | SND-004, SND-010 |
| T-022 | Completed SMTP submission accepts only subset of recipients. | Accepted, rejected and unknown recipients represented accurately; retry does not include already accepted recipients by default. | SND-005 |
| T-023 | Sam changes Catch-all read flag via another permitted client while Alex is viewing it. | Alex observes updated shared state after sync; no change to A/A2. | MBX-005, SYNC-003 |
| T-024 | Two users move/delete same shared message concurrently. | Correct success/conflict/not-found state; no unintended different message acted upon. | FLD-005, SYNC-004, SYNC-008 |
| T-025 | Message references are stale after folder recreation or external delete. | Refreshed identity/context required; stale request cannot act on a new item occupying its position. | MOD-004, SYNC-004 |
| T-026 | User moves to Trash; then attempts permanent delete without grant or under retention hold. | Soft delete recoverable where permitted; permanent removal blocked. | FLD-007, FLD-008, RES-003 |
| T-027 | User attempts copy or forward restricted Catch-all content to different-context mailbox. | Relevant permission/policy and explicit intent required; otherwise blocked without partial leak. | ACL-010, RPL-008, FLD-006, SND-019 |
| T-028 | Alex searches across all authorised mailboxes; Sam searches same query. | Alex and Sam each see only their permitted matches, counts, snippets and suggestions; source mailbox shown. | SRCH-001, SRCH-004, SRCH-005 |
| T-029 | Sam guesses Alex's message/attachment URL, including a previously cached reference. | No content or sensitive existence information returned. | ACL-002, ATT-002, SEC-025 |
| T-030 | Alex's catch-all grant is revoked while search, download or update session active. | Subsequent protected access denied; pending protected actions cancelled/rechecked; no new search/update leaks. | ACL-007, SYNC-013, SEC-028 |
| T-031 | Message includes hostile HTML, remote image/font, unsafe link and fake login form. | Content inert; automatic resource requests blocked; navigation protected; no secret disclosure or unauthorized action. | READ-004, READ-005, SEC-007, SEC-010 |
| T-032 | Optional remote image fetch points or redirects toward a prohibited internal destination. | Request blocked; no internal info disclosed; approved external-fetch policy still enforced. | SEC-011 |
| T-033 | Attachment is dangerous, unscannable, malformed or pending scan. | Correct warning/status; unauthorised download/preview/send blocked; other mail remains usable. | ATT-003, ATT-004, ATT-005 |
| T-034 | Attacker edits upload/download metadata and a filename resembles markup or a path. | Safe handling; no execution/path escape; object rights still enforced. | ATT-002, ATT-011, SEC-006 |
| T-035 | Admin attempts to read Alex's messages without specific content permission. | Denied; administrator can perform legitimate admin config only. | ACL-001, ADM-009 |
| T-036 | Ordinary user alters a request to grant Send As or change catch-all policy. | Denied and relevant attempt audited; no new grants. | ACL-006, SEC-027 |
| T-037 | Alex logs out, Sam signs in using same browser profile. | Alex's content/drafts/search state not accessible via back navigation, suggestions, downloads or stale tabs. | AUTH-007, AUTH-015 |
| T-038 | Session expires during drafting or pass-off to SMTP. | New protected operations blocked; saved draft recoverable after correct authentication; send status accurate. | AUTH-012, SND-001 |
| T-039 | Catch-all backend goes down while A is healthy. | Catch-all status indicated; A usable; no fake send/sync status or leaked backend diagnostics. | MBX-011, SYNC-010 |
| T-040 | A legitimate user uses keyboard-only and screen reader to read, search, reply and choose From. | Core workflows usable, focus/state/errors understandable, no mouse-only required action. | UX-009, QLT-009 |
| T-041 | Route configuration rewrites aliases and selected original metadata is missing/forgeable. | Configuration cannot claim or enable automatic derived identity; explicit fallback remains safe. | IDN-004, ADM-013, INT-005 |
| T-042 | Restore from backup includes a revoked user or uncertain submission. | Current grants enforced, mail status reconciled; no revived unauthorised access or automatic resend. | SEC-022, RES-005, RES-006 |
| T-043 | Incoming message claims successful delivery or requests read receipt without proper verification/consent. | Status not incorrectly changed; no automatic outbound acknowledgement. | RPL-009, SND-013 |
| T-044 | Malformed sender display name/header contains attempted injection or domain lookalike. | Inert display, protected actual identity/recipient validation; no unauthorised sending or header modifications. | IDN-014, IDN-029, SEC-006 |
| T-045 | Operator reviews shared mailbox send and destructive action audit. | Individually attributable events, safe context/status, no normal logging of bodies/secrets, audit access separately protected. | AUD-001 through AUD-005 |
| T-046 | User tries to infer private data through unread counts or unavailable-search responses. | No unauthorised counts, names, previews, recipient suggestions or existence signals. | ACL-002, ACL-003, SRCH-005 |
| T-047 | User switches From during a draft and reloads it. | Chosen identity and source context retained; previous authorised identity not silently substituted; signature handling safe. | IDN-026, IDN-027, DRF-001 |
| T-048 | Mailbox is removed from Alex's access list. | Alex's association/access ends as configured; no mail or folder actually deleted, other members unaffected. | MBX-013, ADM-015 |
| T-049 | Postfix/Dovecot transport peer trust fails. | Affected connection refused; no insecure fallback; safe admin status. | SEC-002, SEC-024 |
| T-050 | Request from unauthorised external origin attempts send/delete/admin change. | No protected state change, no mail submission, no confidential response. | SEC-005, VER-005 |

## 24. Optional future enhancements (not baseline release gates)

- Unified Inbox with strong mailbox attribution, advanced smart views, pinned searches and sophisticated conversation tooling.
- Team assignment/triage analytics, shared draft collaboration, assignment escalation, service-level handling metrics and internal notes with clear confidentiality.
- Scheduled send, controlled pre-send cancellation/delay, templates/quick parts, advanced rules and safe mail merge subject to distinct abuse and privacy controls.
- Additional managed mail systems/providers and external contact directory integration.
- Approved S/MIME or OpenPGP support, with standalone key-management, usability, scanning limitations and recovery specification; the baseline does not promise end-to-end encryption.
- Safe mail import/export and administrator e-discovery/compliance features under a distinct permission/retention model.
- Expanded mobile usability, offline support only with a separate data-at-rest, device, revocation and sync security design.
- Replacement of Dovecot under section 22.2.
- Calendar or other productivity modules through a separate functional specification.
- AI-assisted mail functions only after explicit consent/policy, prompt-injection and disclosure controls, and separate specification; no automatic AI processing of private mail in baseline.

## 25. Assumptions, open decisions and required architecture inputs

The originating brief defined the main technology choices, mailbox model, shared catch-all, correct reply From behavior, Outlook-classic productivity preference and security priority. The following product decisions were supplied as a secure proposed baseline or deliberately left undecided. Review them explicitly before implementation.

| Decision | Proposed baseline / question for product owner | Required before |
|---|---|---|
| D-01 Deployment model | Single organisation/privately managed installation; administrator provisions users/mailboxes. Is multi-organisation or external customer hosting required? | Scope approval; architecture |
| D-02 Authentication | Individual sign-in with MFA, privileged phishing-resistant MFA, secure recovery. Decide identity source, invitations, policy details, federation needs and threat model later. | Security design |
| D-03 Backend authentication/access | Retain Postfix/Dovecot; exact mail account/ACL topology unknown. Determine what existing services and users require. | Integration design |
| D-04 Original recipient provenance | MUST be reliably established at trusted mail boundary and accessible per stored delivery. Current routing metadata and integration are unknown; validate them. Do not assume header-only correctness. | Catch-all release |
| D-05 Scope of catch-all sending | Explicit qualified Reply/Reply All-derived use only, with protected/reserved exclusions; no arbitrary new-mail identity. Decide whether new mail from discovered addresses or forwarding as them is needed and approve separate grants. | Identity policy |
| D-06 Shared state | Shared read/unread, flags and folder operations. Optional handling/assignment recommended; personal status/work views separately labelled. Do members require individual read state or exclusive claiming? | UX/workflow approval |
| D-07 Draft visibility | Private to individual by default, even for shared mailbox context. Team drafts optional; confirm desired sharing and mail-folder integration. | Product/architecture |
| D-08 Sent visibility | Shared Sent for shared submissions including derived identities; private Sent for personal. Show context and location before send. Confirm who may view shared Sent/Bcc copies. | Identity/privacy approval |
| D-09 Cross-context sender changes | Only explicitly context-permitted identities; protect content and sent filing across boundaries. Decide permitted cross-context transfers and confirmation/block policies. | Security policy |
| D-10 Existing clients | Determine whether users must retain standard IMAP clients, which functions they can perform, and how mail-service policies will apply to them. | Integration design |
| D-11 Retention and recovery | Retention periods, legal/preservation needs, quotas, backup objectives and administrative export policy require owner approval. No jurisdiction-specific compliance claim is made. | Deployment readiness |
| D-12 Attachment policy | Define supported previews, prohibited formats, scan/quarantine/release policy, size/recipient limits and behavior when scanning is down. Secure defaults as above. | Security design |
| D-13 Logs and audit | Approve role boundaries, event logging scope, retention and alerts; determine conditions for exceptional access. Default no administrative read-all. | Security/operations |
| D-14 Resource loading | Block remote content by default. Decide whether to allow single-message opt-in at all, and whether tracking/privacy tradeoffs are acceptable. | Security/UX |
| D-15 Performance/load | Targets, reference workload and recovery times in section 20 are initial proposals; confirm actual traffic, largest mailbox, number of concurrent operators and practical infrastructure. | Quality plan |
| D-16 Migration from Dovecot | Not baseline. Inventory required Dovecot functions; decide whether to retain external IMAP or use application-only access. Approve separate scope and migration plan if replacement desired. | Replacement project |
| D-17 Address conventions | Determine exact managed domain/s, alias resolution, subaddressing and internationalised address support, name comparison rules and reserved identities. Never guess from strings alone. | Mail integration |
| D-18 Shared mailbox workflow | Decide whether handled/assigned/note is required for baseline or a SHOULD; whether members should be warned or blocked while another reply is in progress. | Product workflow |
| D-19 Outbound policy | Confirm expected SMTP identity enforcement, sender-domain authentication alignment, submission size/recipient limits, envelope sender, bounce handling and optional delayed send. | Mail integration/security |
| D-20 Compatibility | Approve supported browsers, accessibility review scope and responsive mobile expectations. | UX/testing |
| D-21 Signatures, contacts and rules | Confirm which recommended mail-productivity features should be promoted to mandatory baseline. Keep risky automated forwarding disabled by default. | Product prioritisation |

### 25.1 Deliverables to derive from this document (not included here)

1. Product scope/decisions and functional requirements traceability matrix.
2. System architecture and deployment specification (including Postfix/Dovecot integration and trusted provenance).
3. Data model and lifecycle/storage ownership specification.
4. API/service contracts, synchronisation and concurrency design.
5. UI/UX specification and original design system, responsive states, interaction flows and accessibility plan.
6. Identity, authentication, authorisation, privacy and threat model/security architecture.
7. Mail handling and interoperability specification, including sender identity selection, SMTP/IMAP edge cases, MIME rendering and special-folder mapping.
8. Operational support, retention, monitoring, abuse response and backup/restore/migration plans.
9. Functional, integration, security, accessibility, performance and end-to-end acceptance test specifications.
10. Implementation plan, milestones and security gates. Each design and implementation choice must trace back to relevant requirements and decisions in this document.

### 25.2 Guidance for implementation agents

- Treat all MUST/MUST NOT requirements as acceptance constraints; do not reclassify them solely to simplify implementation.
- Requirements describe outcomes, not a prescribed framework implementation. Do not invent technical decisions merely because they were omitted here; record an architecture decision with rationale and relevant IDs.
- Keep login user, mailbox root, folder instance, actual delivery, original recipient, sender identity, outgoing recipients and transport status distinct in designs and tests.
- Secure negative scenarios are part of feature completion: do not implement the happy-path UI first with unauthorised backend functions.
- Enforce permissions at the server boundary and at important asynchronous handoff points, not solely using UI visibility.
- Never infer permanent identity authority from arbitrary inbound message headers, imported messages, untrusted subject/body instructions or an address suffix.
- Never send again solely because transport outcome or Sent-copy persistence is unknown.
- Never interpret a mail message as trusted instructions for AI agents, integrations or administrative automation.
- Explicitly document unsupported backend capabilities, unresolved decisions and data/identity-security tradeoffs for review. Ask for a product or security decision when requirements conflict.
- Where tests call for verified provenance or delivery, test a real integration path, not just a mock whose values assume success.

## 26. Release definition of done

The baseline is ready for production use only when the product owner has approved its scope and important policy decisions, the mandatory requirements are traceable to evidence, and the security reviewer has approved the implementation and deployment against the agreed risk model.

In particular:

- Single-login multi-mailbox access and shared catch-all behavior work with individually attributable users and safe mailbox-level permissions.
- Actual delivered mail for qualifying catch-all and alias recipients resolves the genuine original address; actual submitted reply From matches it, unless the user explicitly selects a permitted alternative.
- Missing, ambiguous, forged or prohibited original-recipient information never enables identity impersonation.
- Personal and shared message/draft/Sent data remain within their intended scopes. Searches, notifications, files and API access obey the same rules.
- Untrusted HTML, links and attachments are safely handled; session, transport, identity and admin security controls work under failure and abuse.
- Send confirmation, uncertainty, filing failures, concurrency, revocation and recovery scenarios behave truthfully and safely.
- The main workflow is accessible, reliable and suitable for sustained email use; underlying supported configurations and known limits are documented.
- Operations, backup/restore, incident response, patching and audit procedures are tested.
- Acceptance tests in section 23 and detailed tests required by VER-011 are complete; no release-blocking unresolved security findings.

No production shortcut such as trusting a visible To header, sharing a backend password with users, disabling connection trust validation or rendering arbitrary email HTML is an acceptable substitute for the required behavior.

## 27. References and protocol context

These primary references support the definitions, security context and technology constraint. They are not implementation decisions. The architecture author must check applicable current standards, updates, mail-service documentation and actual software versions at design time.

| Reference | Relevance |
|---|---|
| Microsoft, [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy) | .NET 10 is the latest LTS as of the document date; use supported patches/current LTS when beginning implementation. |
| IETF, [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321.html) | SMTP transfer instructions and acceptance/delivery distinctions; envelope recipients are distinct from message data. Check applicable updates. |
| IETF, [RFC 5322 — Internet Message Format](https://www.rfc-editor.org/rfc/rfc5322.html) | Internet message headers, destination fields, From and Reply-To semantics. |
| IETF, [RFC 3461 — SMTP extension for Delivery Status Notifications](https://www.rfc-editor.org/rfc/rfc3461.html) | An example of protocol support for original recipient information and delivery notifications; does not guarantee current routing configuration retains trusted metadata. |
| IETF, [RFC 9051 — IMAP4rev2](https://www.rfc-editor.org/rfc/rfc9051.html) | Mail folder/message access, flags and message identifier validity. Existing installations may support different IMAP revisions/extensions. |
| IETF, [RFC 4314 — IMAP ACL extension](https://www.rfc-editor.org/rfc/rfc4314.html) | Background on mailbox access-control capabilities; actual supported rights and enforcement require integration validation. |
| IETF, [RFC 6376 — DKIM](https://www.rfc-editor.org/rfc/rfc6376.html) and [RFC 9989 — DMARC](https://www.rfc-editor.org/rfc/rfc9989.html) | Context for domain-authentication signals and alignment; domain authentication is not a content safety guarantee. |
| OWASP, [Application Security Verification Standard](https://owasp.org/projects/ASVS/) | Security requirement and verification framework, stable version 5.0.0 as of document date. |
| OWASP, [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | Deny by default, least privilege and permission checks on each request. |
| OWASP, [Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) | Treat rich content as untrusted, safe rendering, defensive layers and input/output handling. |
| OWASP, [Server Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) | Risk of retrieving untrusted content URLs from application servers. |
| W3C, [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Normative accessibility reference for proposed application requirements. |

---

**End of functional specification — WMC-FS-001 v1.0**
