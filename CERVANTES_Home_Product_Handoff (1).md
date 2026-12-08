# CERVANTES Home — product and development handoff

**Owner:** Martin Cervantes  
**Prepared:** 3 December 2026, America/Mexico_City  
**Status:** Discovery input for the person beginning software development. This is not an approved implementation specification.  
**Companion:** `CERVANTES_Home_Development_Guide.html`

## 1. What we want to achieve

Build a private household web app that gives the family one place to enter and coordinate calendar events, tasks, and supermarket lists. It should be easy enough to use throughout an ordinary day from a phone and useful as a shared overview at home.

Working name: **CERVANTES Home**. The app belongs within the wider Homelab project. Its purpose is household coordination; the Homelab Control Plane continues to manage infrastructure and devices.

The intended outcome is practical: family members can add information when they remember it, see what others have added, and act on the same current information. The project should produce a maintainable service that someone other than its original developer can understand, operate, and extend.

## 2. What is established, proposed, and still open

| Status | Meaning | Items |
|---|---|---|
| Explicit request | Directly requested in this conversation | Internal Home web app; calendar input; task input; supermarket lists; developer handoff; agentic development with SDD; references to Impeccable, Ponytail, and `addyosmani/factory`. |
| Earlier planning context | Recovered from previous project discussions; validate against current plans | Personalized family portal; photos, reminders, household service links, user-specific content; separation from the Control Plane; VPN for device/network access and AD/SSO for identity; a restricted household display. |
| Proposed MVP | Recommended scope to discuss during discovery | Shared Today view, local event CRUD, task ownership and completion, shared shopping lists, member accounts, persistence, access controls, basic recovery and deployment documentation. |
| Later possibilities | Backlog candidates, not commitments | Calendar provider synchronization, recurring events/tasks, notifications, meal planning, pantry inventory, home controls, photos, kiosk idle mode, child routines, voice or natural-language entry. |
| Open decisions | Must be resolved before the relevant implementation | Repository placement, stack, identity integration, exact access model, edit permissions, calendar providers, offline behavior, reminder channels, first release scope and delivery dates. |

Do not turn earlier assistant suggestions or this document's recommendations into approved requirements without recording the product decision.

## 3. People and usage contexts

**Adult household members:** add events, manage tasks, and maintain the same shopping list from their own devices. Ownership and visibility should be understandable without technical explanations.

**Household administrator:** manages membership and household settings. This is an application role, not automatically a Homelab infrastructure administrator.

**Shared display, if included later:** a tablet that shows only explicitly allowed household information. It uses a restricted display identity and offers a defined way to enter and leave interactive mode. A shared screen must not expose private records merely because it is inside the house.

**Child view, if included later:** predictable navigation, short labels, icons with text, and clear routines. Discover actual family needs before adding points, rewards, or other gamification.

Proposed product language is Spanish first, with strings separated from code so English can be added. Confirm this with the owner. Use the household timezone `America/Mexico_City` and locale-aware formatting; do not hard-code a UTC offset.

## 4. Proposed first-release requirements

These IDs are starting points for traceable specifications. The scope in each row remains subject to discovery approval.

| ID | Capability | Observable outcome |
|---|---|---|
| HOME-01 | Today overview | A member sees today's household events, outstanding tasks, and a shopping-list summary, with clear links to act. |
| CAL-01 | Calendar entry | A permitted member creates, edits, and deletes a local event with title, date/time or all-day status, and optional notes and participants. Saved events survive reload and service restart. |
| CAL-02 | Calendar views | Members can see upcoming events in an agenda and a usable calendar view. The same event has consistent dates on all devices. |
| TASK-01 | Task entry | A member creates a task with title, optional owner, optional due date, and notes. A permitted member completes or reopens it. |
| SHOP-01 | Shopping-list entry | Members add an item with optional quantity/unit and category, edit it, mark it purchased, and undo that action. Start with one shared list unless multiple lists are approved. |
| SHARE-01 | Shared updates | Changes made by one member become visible to another within the agreed refresh budget. Parallel edits cannot silently erase each other's work. |
| ACCESS-01 | Member access | The server authenticates users and checks household membership and action permissions on every relevant request. Changing a URL or identifier cannot bypass access. |
| DATA-01 | Durable data | Events, tasks, and shopping items persist through application restart. An agreed backup can be restored into a clean environment. |
| UX-01 | Everyday input | Primary entry actions work on phones without desktop-only controls. Loading, empty, success, error, and connection-loss states are explicit. |

## 5. Key journeys

1. **Plan an appointment.** Open Home, choose Add → Event, enter the details, save, and see it on the shared calendar. Invalid dates receive a useful error. Retrying after a network interruption does not create duplicate appointments.
2. **Assign a household task.** Add a task, select a household member, optionally set a due date, and save. Completion updates the shared state and can be reversed.
3. **Prepare and use the supermarket list.** One person adds milk at home; another sees it on their phone at the store, marks it purchased, and can undo an accidental tap. A connection failure must not appear as a successful server save.
4. **Check the day.** Open Today and understand the next appointment, the tasks needing attention, and what remains to buy. Shortcuts lead directly to the corresponding item.
5. **Recover the service.** An operator follows documented steps to restore application data and configuration, then confirms the three core journeys work.

Use these journeys to guide interviews and prototypes. Do not make dashboard aesthetics the only acceptance evidence.

## 6. Proposed information architecture

| Area | Primary content | Primary actions |
|---|---|---|
| Today | Today's agenda, due tasks, shopping summary | Add item; open event/task/list |
| Calendar | Agenda and calendar | Add/edit event; choose date/view |
| Tasks | Open and completed tasks, optional member filters | Create; assign; complete; reopen |
| Shopping | Shared list, purchased items | Add; change quantity; purchase; undo |
| Settings | Profile, household members, permissions | Manage only what the role allows |

A persistent Add action should offer Event, Task, and Shopping item. Design for quick entry and a visible saved state. A future Services section can link to household tools, showing only destinations available to the current user.

## 7. Data concepts to resolve during design

| Concept | Initial fields or relationships | Decisions needed |
|---|---|---|
| Household / Membership | Household ID, user ID, role, status | One household initially; do not build multi-tenant SaaS without a requirement. |
| User | Stable identity-provider subject, display name, locale | Local development identities vs production integration; account removal behavior. |
| Event | ID, household, title, start/end, timezone, all-day date, creator, participants, revision | Private vs shared events; recurrence; exceptions; provider ownership. |
| Task | ID, household, title, assignee, due date, status, completed by/at, revision | Date-only vs timestamp deadlines; recurrence and assignment permissions. |
| Shopping list / Item | List ID, household, item ID, name, quantity/unit, category, purchased state, revision | Duplicate items, item ordering, history retention, multiple stores. |
| Change metadata | Creator/updater, timestamps, revision | Optimistic concurrency, idempotent retries, conflict presentation. |

Model date-only values separately from instants. Store enough timezone information to render appointments correctly. Use server-side validation and transactions for updates. Define conflict handling explicitly; silent last-write-wins is unsuitable for edits that lose another person's changes.

## 8. Homelab integration and architecture boundaries

Existing project context includes Docker/Compose, private HTTPS through Caddy, WireGuard access, Samba AD, and monitoring/backup services. This handoff does **not** verify their current configuration, capacity, or suitability. Inspect the current repository and deployment before choosing integration details.

- Keep Home's runtime and permissions separate from the infrastructure Control Plane. The app should not need Docker socket access, host root access, or infrastructure administration credentials.
- Network access and application identity solve different problems. WireGuard access does not itself identify which household member is making a request.
- Validate the identity design. Samba AD does not by itself establish that an OIDC provider already exists. Prefer an established identity integration over building a password system or collecting domain administrator credentials.
- Decide whether Home belongs in a dedicated repository or an existing application area; document ownership, deployment boundaries, and shared infrastructure references.
- Prefer one deployable application with clear modules unless a specific constraint justifies more services. Document database choice and backup implications in an architecture decision record.
- Start with native events/tasks/shopping data. Treat external calendar sync as a separately specified integration with clear read/write direction, token storage, conflict rules, and deletion behavior.

## 9. Quality expectations and proposed acceptance budgets

The following numbers are **proposed targets**, not measurements or existing service commitments.

| Area | Proposed acceptance |
|---|---|
| Input speed | A returning member can add a basic task or grocery item within 15 seconds in a moderated usability check. |
| Device support | Core journeys work at 360 px phone width, a household tablet size, and desktop width without page-level horizontal scrolling. |
| Responsiveness | Common saves acknowledge within 1 second on the agreed home-network test setup; show progress and failures when slower. |
| Shared state | A second active device sees an update within 5 seconds under normal connectivity. Choose polling, SSE, or another method based on evidence. |
| Accessibility | Target WCAG 2.2 AA; verify keyboard use, labels, focus, contrast, meaningful errors, and touch interaction. Automated checks do not establish full compliance. |
| Data integrity | Reject unauthorized writes, detect conflicting edits, prevent retry duplicates, and retain committed data after restart. |
| Recovery | Proposed RPO: 24 hours; proposed RTO: 2 hours. Confirm the owner's tolerance and demonstrate a restore before real reliance. |
| Operations | Health endpoint, redacted logs, deployment/migration instructions, a tested rollback or restore path, and resource usage recorded on target hardware. |

Privacy requirements include server-side authorization, minimal personal data, encrypted transport, secrets outside source control, and a defined session/logout policy. Cache policy must avoid leaving private records on shared devices after logout.

## 10. Development approach: agentic SDD

Here SDD means **specification-driven development**. Humans own intent and consequential decisions. Agents help research, draft specifications, implement bounded changes, and produce evidence. A clean transcript or a successful agent exit is not acceptance evidence.

Use [Addy Osmani's Factory](https://github.com/addyosmani/factory) as the requested reference. The companion HTML explains the exact materials to read and how to adapt them. Use Impeccable for deliberate UI work and Ponytail for disciplined reuse and scope. These tools have different roles; none substitutes for product requirements, deterministic checks, or access-control tests.

Recommended sequence:

1. **Discover:** validate users, scope, references, the current Homelab boundary, and build-vs-adapt options.
2. **Specify:** capture behavior, failure cases, permission rules, acceptance scenarios, and explicitly deferred scope.
3. **Design:** agree architecture, contracts, data model, risks, and prototypes before implementation.
4. **Scaffold:** establish reproducible setup, app skeleton, database/migrations, checks, CI, instruction files, and synthetic fixtures.
5. **Deliver a vertical slice:** implement Shopping item → server authorization → persistence → second browser → purchased/undo. This is the first suggested business slice because it tests the shared-state boundary with relatively little calendar complexity.
6. **Extend:** add calendar and task slices, then Today, based on approved priorities.
7. **Release and operate:** verify recovery, document deployment, observe actual family use, and refine the backlog.

For every feature maintain requirement → scenario → task → PR → test evidence. Reconcile specs after an accepted change so documentation describes actual behavior. When diagnosing a defect, preserve the reproducer and repair the cause; do not rewrite expected behavior simply to obtain a green suite.

## 11. First deliverables expected from the developer

- A short discovery record with confirmed needs, assumptions, open decisions, and agreed MVP.
- A build-vs-adapt assessment of relevant household apps, including customization cost, licensing, authentication fit, data export, and operating burden.
- An approved product specification with IDs, journeys, permission matrix, and acceptance scenarios.
- Wireframes/prototype for phone input and the shared overview; tablet/kiosk scope explicitly decided.
- Architecture and data model, identity/integration decisions, API contracts, and migration/recovery approach.
- A repository skeleton with genuine checks, documented local setup, CI, Factory configuration, and pinned tool provenance.
- One working vertical slice with demonstrable persistence and two-user behavior before broad feature implementation.
- A prioritized backlog, dependency order, first-release plan, and identified risks. Estimate after discovery rather than inventing dates now.

## 12. Open decision register

| Decision | Owner | Resolve before |
|---|---|---|
| MVP includes Today, assignment, multiple lists, recurrence? | Martin + developer | Product specification |
| Spanish-first UI and permitted household members? | Martin | UX and membership design |
| Dedicated repo or existing Homelab application area? | Developer proposes; Martin decides | Scaffolding |
| Stack and database; reuse an existing app or build? | Developer proposes; Martin decides | Architecture |
| Existing SSO provider and user-provisioning path? | Homelab owner + developer | Authentication implementation |
| LAN/VPN-only access or another approved remote path? | Homelab owner | Deployment design |
| Shared/private items and who may edit another person's data? | Martin + household | Authorization scenarios |
| Google/Apple/Outlook/CalDAV integration and direction? | Martin + developer | Calendar sync scope |
| Offline read-only, queued writes, or online-only first release? | Martin + developer | Cache/sync design |
| Reminder channel, quiet hours, and retry expectations? | Martin + household | Notification work |
| Photo/tablet/kiosk requirements and display privacy? | Martin + developer | Shared-display release |
| Acceptable recovery loss/downtime and backup destination? | Homelab owner | Production readiness |

## 13. Product references

These are references for discovery, not selected dependencies or endorsements of suitability.

| Reference | Look for | Link |
|---|---|---|
| Homechart | Breadth of household coordination | https://homechart.app/ |
| FamilyWall | Family entry and coordination flows | https://www.familywall.com/ |
| Cozi | Simple calendar and shared-list journeys | https://www.cozi.com/ |
| Skylight Calendar | Shared household display and routines | https://myskylight.com/calendar/ |
| Family Dashboard | Self-hosted implementation and screenshots; audit before reuse | https://github.com/stratolabhq/Family-Dashboard |
| Grocy | Grocery and inventory concepts if that scope grows | https://grocy.info/ |

## 14. Handoff boundary

This package captures the product direction and provides a development setup guide. It does not create or modify an application repository, install tools, configure GitHub, schedule agents, or deploy a service. The next person should begin discovery and produce the first reviewable specification and architecture decisions, then use the guide to establish the development environment.
