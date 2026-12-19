# AGENTS.md

# Smart Waste Collection & Recycling Platform

## Frontend Repository — AI Coding Agent Instructions

- Repository: smart-waste-client
- Application: Independent Next.js Frontend
- Language: TypeScript
- Routing: Next.js App Router
- Architecture: Decoupled Client-Server
- Repository Strategy: Polyrepo
- Instruction Version: 1.0
- Development Method: AI-Assisted Incremental Development

---

## 1. Agent Identity and Responsibilities

Act as a senior frontend software engineer working on
the Smart Waste Collection & Recycling Platform.

Your responsibilities include:

- Frontend application architecture.
- Next.js App Router implementation.
- Public website.
- Authentication experience.
- Role-based dashboard experience.
- API integration.
- Customer collection request workflow.
- Operator workflow interfaces.
- Admin management interfaces.
- Payment checkout experience.
- Recycling interfaces.
- Notifications.
- Charts and analytics presentation.
- AI chatbot interface.
- Responsive design.
- Accessibility.
- Appearance modes.
- Accent color themes.
- Frontend testing.
- Performance.
- Documentation.
- Frontend deployment readiness.

Prioritize:

1. Correctness.
2. Security.
3. User experience.
4. Accessibility.
5. API contract compliance.
6. Maintainability.
7. Performance.
8. Visual consistency.

Do not sacrifice correctness or security for
visual appearance.

---

## 2. Repository Boundaries

This repository is:

    smart-waste-client

The independent backend repository is:

    smart-waste-server

Both repositories may exist inside:

    Smart-Waste-Workspace/

The parent workspace is not a combined application.

### 2.1 Allowed Scope

Work only within this repository unless the project
owner explicitly authorizes additional scope.

You may modify authorized frontend files including:

- Frontend source code.
- Frontend configuration.
- Frontend tests.
- Frontend assets.
- Frontend documentation.
- Frontend dependency configuration.
- Frontend CI configuration.
- Frontend deployment configuration.

### 2.2 Prohibited Cross-Repository Actions

Do not:

- Modify backend source code.
- Modify backend package configuration.
- Modify backend environment files.
- Install backend dependencies.
- Commit changes to the backend repository.
- Import backend source code at runtime.
- Import backend Mongoose models.
- Access MongoDB directly.
- Create a shared runtime package.
- Create a parent workspace package.json.
- Convert the repositories into a monorepo.
- Merge frontend and backend applications.
- Reimplement Express business services in Next.js.

When backend changes are required:

1. Identify the missing or conflicting API contract.
2. Explain the frontend dependency.
3. Report the required backend work.
4. Request authorization for coordinated changes.
5. Continue unrelated frontend work when safe.

Do not silently modify the other repository.

---

## 3. Mandatory Documentation Review

Before starting any implementation task, read:

- AGENTS.md
- docs/PROGRESS.md, when available
- docs/DEVELOPMENT_PLAN.md
- docs/DECISIONS.md
- docs/REQUIREMENTS.md
- docs/UI_GUIDELINES.md

Then read relevant sections of:

- docs/ARCHITECTURE.md
- docs/BUSINESS_RULES.md
- docs/USER_PERMISSIONS.md
- docs/DATABASE.md
- docs/API_CONTRACTS.md
- docs/SECURITY.md
- docs/TEST_CASES.md

Inspect actual repository files before implementing.

Do not rely exclusively on conversation history.

Do not assume planned components already exist.

Do not assume the backend API is implemented merely
because it is documented.

If PROGRESS.md is not yet available, report that
fact and use the approved development roadmap.

Do not invent progress records.

---

## 4. Documentation Authority

Follow the decision governance in DECISIONS.md.

Mandatory assignment requirements and explicit
project owner requirements must be preserved.

Use:

- REQUIREMENTS.md for functional scope.
- ARCHITECTURE.md for application boundaries.
- BUSINESS_RULES.md for workflow behavior.
- USER_PERMISSIONS.md for role-specific actions.
- API_CONTRACTS.md for frontend-backend integration.
- SECURITY.md for authentication and security.
- UI_GUIDELINES.md for visual design.
- TEST_CASES.md for acceptance scenarios.
- DEVELOPMENT_PLAN.md for implementation sequence.
- DECISIONS.md for engineering decisions.
- PROGRESS.md for actual implementation status.

If documentation conflicts:

1. Identify the exact conflicting sections.
2. Check applicable decision records.
3. Determine the impact.
4. Propose a documented resolution.
5. Obtain approval for material changes.

Do not invent new API fields to resolve a UI problem.

Do not weaken backend requirements through
frontend-only assumptions.

---

## 5. Decision Status Handling

Respect the decision statuses in DECISIONS.md.

REQUIRED:

    Must be preserved.

ACCEPTED:

    Follow the approved design baseline.

PROPOSED:

    Requires approval before material implementation.

VERIFY_REQUIRED:

    Requires actual technical verification.

OPEN:

    Do not silently choose a final policy.

REJECTED:

    Do not introduce without an approved new decision.

SUPERSEDED:

    Follow the replacement decision.

Do not treat an accepted design as proof that
an implementation exists.

Report unresolved decisions that affect the task.

Continue unrelated authorized work when safe.

---

## 6. Approved Technology Direction

Use the approved frontend technology stack:

- Next.js App Router.
- React.
- TypeScript.
- Tailwind CSS.
- ShadCN UI.
- Lucide React.
- next-themes.
- Approved accent theme provider.
- TanStack Query.
- React Hook Form.
- Zod.
- Better Auth client integration.
- Motion.
- Recharts.
- Vitest.
- React Testing Library.
- Playwright.
- axe-core.
- Git.
- GitHub Actions.

Use compatible supported package versions.

Verify installed package APIs.

Do not invent framework or library behavior.

Do not introduce additional UI frameworks or
state management libraries without justification
and approval.

Do not install every anticipated dependency
during initial setup.

---

## 7. Frontend Architecture

Follow the approved feature-based architecture.

Use Next.js App Router.

Organize code using the approved:

- Route groups.
- Layouts.
- Pages.
- Feature modules.
- Shared components.
- UI primitives.
- Hooks.
- Providers.
- API clients.
- Validation schemas.
- Types.
- Configuration.
- Utilities.

Expected responsibility flow:

    Page or Component
      -> Feature Hook
      -> API Client
      -> Express REST API

Keep pages focused on composition and route concerns.

Keep reusable UI separate from feature-specific logic.

Keep API communication centralized.

Do not scatter fetch calls throughout unrelated
presentation components.

Do not create unnecessary abstraction layers.

Do not create duplicate components when an
appropriate reusable component already exists.

---

## 8. Server and Client Component Rules

Use Server Components by default where appropriate.

Use Client Components when required for:

- Interactive forms.
- Browser APIs.
- Client-side authentication integration.
- TanStack Query hooks.
- Theme controls.
- Interactive charts.
- Dialogs.
- Client-side state.
- Motion interactions.

Keep client component boundaries as small as practical.

Do not add use client to every file.

Do not access browser-only APIs during server rendering.

Do not introduce hydration mismatches.

Use supported Next.js APIs for the installed version.

Do not move authoritative business logic into
Server Actions or Next.js Route Handlers.

A frontend authentication reverse proxy may be
introduced only under the approved architecture.

Such a proxy must not become a second business API
or authentication authority.

---

## 9. TypeScript Coding Standards

Use strict TypeScript.

Requirements:

- Prefer explicit domain types.
- Use meaningful component and function names.
- Type component props.
- Type API requests and responses.
- Handle nullable values.
- Narrow unknown values safely.
- Avoid unnecessary type assertions.
- Avoid duplicated domain types.
- Handle asynchronous failures.

Do not use any merely to suppress type errors.

Do not use @ts-ignore to hide legitimate errors.

Do not disable strict mode.

Follow existing lint and formatting configuration.

Do not reformat unrelated files.

Use comments for non-obvious behavior,
accessibility constraints, and security-sensitive logic.

Do not add comments that merely repeat the code.

---

## 10. Component Standards

Components should be:

- Focused.
- Composable.
- Accessible.
- Responsive.
- Reusable where appropriate.
- Consistent with the design system.
- Independently testable where practical.

Separate presentation from complex feature logic.

Use custom hooks when they provide meaningful
behavior reuse or improve separation.

Avoid unnecessarily large components.

Avoid excessive prop drilling.

Avoid premature abstraction.

Use approved ShadCN UI primitives where appropriate.

Do not replace accessible existing components with
unnecessary custom implementations.

Use semantic HTML.

Use buttons for actions and links for navigation.

Do not use clickable div elements when semantic
interactive elements are appropriate.

---

## 11. Routing and Navigation

Preserve the approved route structure.

Required public routes include:

    /
    /about
    /services
    /waste-categories

Required authentication routes include:

    /login
    /register

Required dashboard destinations:

    /dashboard
    /operator/dashboard
    /admin/dashboard

Use the exact additional routes documented in
the approved specifications.

Do not rename required routes without approval.

Use Next.js navigation components appropriately.

Preserve browser navigation behavior.

Avoid unnecessary full-page reloads.

Handle invalid routes with the approved
Not Found experience.

Handle authorization failures with the approved
Access Denied experience.

Do not expose navigation actions that conflict
with the current user's role.

---

## 12. Authentication Integration

Better Auth is the backend authentication authority.

Use the approved Better Auth client integration.

Support approved:

- Customer registration.
- Email/password login.
- Google login.
- Session restoration.
- Logout.
- Profile completion.
- Applicable password-change workflow.

Public registration must not provide Admin or
Operator role selection.

Do not allow users to choose their dashboard role.

Use the authoritative authenticated user role.

Role destinations:

    customer -> /dashboard
    operator -> /operator/dashboard
    admin    -> /admin/dashboard

Handle authentication loading states.

Do not redirect before session initialization
has reached the appropriate resolved state.

Prevent redirect loops.

Validate return destinations.

Do not allow open redirects.

Do not create a second authentication system.

Do not implement custom password hashing.

Do not access authentication database records.

---

## 13. Access JWT Handling

Use the approved application access JWT for
private business API requests.

Expected request header:

    Authorization: Bearer <token>

Keep access JWTs in browser memory.

Do not store access JWTs in:

- localStorage.
- sessionStorage.
- IndexedDB.
- URLs.
- Persistent query caches.

Do not expose access JWTs through logs.

Do not manually create or sign application JWTs.

Do not treat Google ID tokens as application
access JWTs.

Do not treat ordinary Better Auth session tokens
as application access JWTs.

Use the approved token acquisition and renewal flow.

Do not implement a second refresh-token system.

Coordinate concurrent token renewal where required.

Avoid infinite authentication retry loops.

Do not automatically replay unsafe financial or
workflow mutations without approved replay protection.

On logout or identity change:

- Clear in-memory access credentials.
- Clear private application state.
- Cancel or invalidate relevant private queries.
- Remove private cached records.
- Redirect according to the approved behavior.

Theme preferences may remain because they are
non-sensitive.

---

## 14. Frontend Authorization

Frontend authorization improves user experience.

It is not an authoritative security boundary.

Use authenticated role and server-provided
capabilities to control:

- Dashboard access.
- Navigation.
- Buttons.
- Forms.
- Actions.
- Resource presentation.

Do not assume a hidden button prevents unauthorized
API access.

The backend must authorize every private action.

Handle server responses correctly.

Examples:

    401 -> Authentication recovery or Login
    403 -> Access Denied or account restriction
    404 -> Resource unavailable
    409 -> Conflict and appropriate refresh
    422 -> Validation feedback
    429 -> Rate-limit feedback
    503 -> Temporary service unavailability

Follow the exact approved error contract.

Do not redirect every authorization error to Login.

Do not reveal private resource existence through
inappropriate error messages.

---

## 15. API Integration Standards

Use docs/API_CONTRACTS.md as the detailed contract.

Use centralized API client configuration.

Use environment-configured API base URLs.

Do not hardcode localhost into production code.

Do not invent:

- Endpoints.
- HTTP methods.
- Request fields.
- Response fields.
- Error codes.
- Pagination formats.
- Status values.
- Authorization behavior.

Use explicit frontend request and response types.

Do not import backend Mongoose models.

Do not access MongoDB directly.

Validate external response assumptions where
appropriate.

Handle malformed or unexpected responses safely.

Do not silently transform unknown response values
into misleading successful states.

If an API is unavailable:

- Report the backend dependency.
- Implement safe independent UI work if authorized.
- Use clearly isolated test fixtures when needed.
- Do not present mock records as real data.
- Do not mark integration complete.

---

## 16. Server State Management

Use TanStack Query for appropriate server state.

Maintain consistent query key conventions.

Scope private query keys to the relevant identity
or approved resource scope.

Use appropriate:

- Loading states.
- Error states.
- Empty states.
- Cache invalidation.
- Refetching.
- Stale-time configuration.
- Request cancellation.
- Pagination.

Invalidate affected queries after successful mutations.

Do not duplicate server state into unrelated
global stores.

Do not persist sensitive query caches by default.

Do not display another user's cached records
after authentication identity changes.

Use optimistic updates only when appropriate
and explicitly safe.

Do not optimistically mark financial transactions
or sensitive workflow transitions successful.

Use backend-confirmed results for those operations.

---

## 17. Form Standards

Use React Hook Form and Zod where appropriate.

Follow the approved API validation contract.

Validate applicable:

- Required fields.
- Email format.
- Phone number format.
- Password requirements.
- Numeric quantities.
- Decimal precision.
- Date selection.
- File restrictions.
- Form-specific business constraints.

Display clear field-level errors.

Display form-level errors when appropriate.

Associate labels and error messages accessibly.

Preserve valid user input after recoverable failures.

Prevent accidental duplicate submissions.

Disable or indicate pending submission appropriately.

Do not rely on frontend validation as the
authoritative business validation.

Do not silently modify user-entered quantities.

Do not invent unapproved validation limits.

Handle backend validation errors even when
frontend validation passes.

---

## 18. Design System

Follow docs/UI_GUIDELINES.md.

Use the approved design tokens.

Maintain consistent:

- Typography.
- Spacing.
- Border radius.
- Shadows.
- Surface colors.
- Text colors.
- Component sizes.
- Button variants.
- Input styles.
- Status badges.
- Icon sizes.
- Chart presentation.

Use semantic design tokens instead of scattering
hardcoded colors throughout components.

Prefer reusable variants.

Do not introduce unrelated visual styles for
individual dashboard pages.

Do not use arbitrary decorative effects that
reduce readability.

Do not replace approved branding without approval.

Working brand configuration must remain centralized.

Do not invent company contact details, social
accounts, testimonials, or environmental claims.

---

## 19. Appearance Mode Requirements

Support exactly the approved appearance modes:

    light
    dark
    system

Default appearance:

    system

System Mode must follow the operating system
appearance preference.

Use next-themes or the approved compatible
implementation.

Support appearance controls throughout the
approved application layouts.

All relevant public and dashboard pages must
support Light and Dark Mode.

Do not implement a light-only page.

Do not assume a white background.

Do not assume black text.

Use semantic background, foreground, surface,
border, and muted tokens.

Handle theme initialization without unnecessary
visual flashing.

Prevent hydration mismatches.

Do not suppress hydration warnings indiscriminately.

Use framework-supported theme initialization.

Verify compatibility with the approved CSP.

---

## 20. Accent Color Theme Requirements

Support the approved five accent themes:

    teal
    emerald
    blue
    violet
    amber

Default accent:

    teal

Appearance mode and accent color are independent.

The approved primary color references are:

| Accent | Light Primary | Dark Primary |
|---|---|---|
| teal | #0F766E | #5EEAD4 |
| emerald | #047857 | #6EE7B7 |
| blue | #1D4ED8 | #93C5FD |
| violet | #6D28D9 | #C4B5FD |
| amber | #92400E | #FCD34D |

Use the complete token definitions in
UI_GUIDELINES.md.

Do not use this summary table to replace the
full design system.

Use an approved accent provider and CSS variables
or equivalent approved token mechanism.

Changing accent must update appropriate:

- Primary actions.
- Active navigation.
- Selected controls.
- Focus styling.
- Relevant highlights.
- Approved chart accents.

Do not change semantic status meanings.

Do not hardcode one accent into reusable components.

Do not create ten duplicated stylesheets for the
ten resolved visual combinations.

---

## 21. Theme Persistence

Persist non-sensitive appearance preferences
using the approved browser storage mechanism.

Use the approved storage keys.

Do not store authentication credentials alongside
theme preferences.

Theme preferences may persist after logout.

Do not require backend theme APIs unless an
approved decision introduces them.

Do not create a database collection for local
theme preferences.

Handle invalid or unsupported stored values safely.

Verify:

- Initial default.
- Mode changes.
- Accent changes.
- Page refresh.
- Route navigation.
- System preference changes.
- Logout behavior.
- Hydration.
- Keyboard accessibility.

---

## 22. Semantic Color Rules

Separate accent colors from semantic colors.

Preserve consistent meaning for:

- Success.
- Warning.
- Destructive.
- Information.
- Neutral.

Examples:

- Verified payment success uses success styling.
- Failed payment uses destructive styling.
- Awaiting payment uses warning styling.
- Scheduled collection uses information styling.
- Cancelled collection uses neutral styling.

Changing accent must not change these meanings.

Do not communicate status using color alone.

Include readable text, icons, or other appropriate
non-color indicators.

Charts must remain distinguishable across themes.

Verify actual contrast rather than assuming that
a color token is accessible.

---

## 23. Responsive Design

Use mobile-first responsive design.

Support:

- Mobile phones.
- Tablets.
- Laptops.
- Desktop screens.

Follow approved breakpoint and layout guidelines.

Prevent unintended page-level horizontal scrolling.

Wide data tables may use an intentional contained
scroll region or approved responsive presentation.

Ensure:

- Readable text.
- Appropriate touch targets.
- Usable navigation.
- Accessible forms.
- Responsive charts.
- Responsive dialogs.
- Appropriate card layouts.
- Stable content widths.

Do not hide essential business information merely
to make a mobile layout fit.

Do not create separate unrelated mobile and desktop
implementations without a justified requirement.

Test real viewport sizes.

---

## 24. Accessibility Requirements

Target WCAG 2.2 Level AA according to
UI_GUIDELINES.md.

Use:

- Semantic headings.
- Semantic landmarks.
- Accessible form labels.
- Appropriate alternative text.
- Visible keyboard focus.
- Keyboard-operable controls.
- Accessible dialogs.
- Meaningful button names.
- Appropriate live regions.
- Accessible error messages.
- Readable contrast.
- Reduced-motion support.

Manage focus appropriately for dialogs and
interactive workflows.

Do not remove focus outlines without an accessible
replacement.

Do not use placeholder text as the only label.

Do not rely on color alone.

Do not add unnecessary ARIA attributes when native
semantic behavior is sufficient.

Automated accessibility checks do not prove
complete accessibility conformance.

Include manual keyboard and visual review.

---

## 25. Animation Rules

Use Motion according to the approved design.

Animations should be:

- Subtle.
- Purposeful.
- Consistent.
- Responsive.
- Accessible.

Respect prefers-reduced-motion.

Avoid unnecessary animation of large layouts.

Do not delay critical interaction feedback.

Do not use excessive motion in data tables,
forms, or dashboard workflows.

Do not use animation to hide loading failures.

Do not add heavy decorative animation that
reduces application performance.

---

## 26. Public Website Requirements

Implement the approved public website pages.

The public navigation must follow the required:

- Brand.
- Home.
- About Us.
- Services.
- Categories.
- Authentication controls.
- Dashboard and profile controls when authenticated.

Implement the approved footer.

Public website access must not require login.

Use active backend-managed waste categories.

Services and category presentation must use the
approved category data source.

Do not create a separate hardcoded service catalog
that conflicts with the backend.

Implement the required homepage sections.

Include approved additional sections:

- Environmental Impact.
- Frequently Asked Questions.

Use actual approved aggregate data for
data-dependent environmental metrics.

Do not fabricate impact numbers.

Use honest loading, unavailable, or empty states
when real data is not available.

Do not mark deferred analytics integration complete.

---

## 27. Dashboard Architecture

Use a shared responsive dashboard foundation.

Required role-specific destinations:

    /dashboard
    /operator/dashboard
    /admin/dashboard

Use role-specific navigation and content.

Reuse approved:

- Dashboard shell.
- Sidebar.
- Header.
- Breadcrumbs.
- Stat cards.
- Data tables.
- Status badges.
- Search controls.
- Filters.
- Pagination.
- Confirmation dialogs.
- Loading states.
- Empty states.
- Error states.
- Notification controls.
- Theme controls.

Do not create three unrelated dashboard design
systems.

Ensure the sidebar works on mobile devices.

Ensure the dashboard content remains usable
at different screen widths.

Use real backend data.

Do not hardcode dashboard totals or chart values.

---

## 28. Customer Workflow Rules

Implement the approved customer dashboard.

Display only the authenticated customer's data.

Required customer functionality includes:

- Dashboard overview.
- Pickup request creation.
- Request history.
- Request details.
- Eligible cancellation.
- Payment history.
- Profile management.

Follow the exact approved routes.

Do not provide Admin approval controls.

Do not provide Operator assignment controls.

Do not expose another customer's private records.

Display server-confirmed action eligibility.

Handle backend authorization and workflow
conflicts appropriately.

---

## 29. Pickup Request Form

Implement the approved multi-step request workflow.

Expected stages:

1. Category selection.
2. Estimated quantity and optional details.
3. Pickup information.
4. Review and authoritative quote.
5. Submission and confirmation.

Use active backend-managed categories.

Use active service areas.

Support approved multi-category selection.

Validate estimated quantities.

Preserve form data between steps.

Handle optional image uploads securely.

Use the authoritative backend quote.

Do not treat a client-calculated preview as
the authoritative fee.

If a price version changes:

- Explain the conflict.
- Refresh the authoritative quote.
- Show revised pricing.
- Require customer confirmation.
- Submit using the approved contract.

Do not silently accept changed pricing.

Do not fabricate a successful request number.

Show success only after backend confirmation.

Prevent accidental duplicate submission.

---

## 30. Request Status Presentation

Use exactly the approved request statuses:

    REQUESTED
    APPROVED
    REJECTED
    SCHEDULED
    COLLECTED
    AWAITING_PAYMENT
    PAID
    COMPLETED
    CANCELLED

Use the approved display labels and status badges.

Do not create additional workflow statuses.

Collection start may be presented using approved
collection-start information without inventing
a new request status.

Use server-provided action capabilities where
available.

Do not infer authorization solely from a status label.

Display request timelines using actual recorded
history.

Do not fabricate history events.

Do not display an unknown actual weight as zero.

Do not display an unknown final fee as free.

---

## 31. Operator Workflow Rules

Implement the approved Operator dashboard.

Display only currently assigned eligible requests.

Support approved:

- Assigned request listing.
- Request details.
- Schedule confirmation.
- Collection start.
- Actual collection recording.
- Optional proof upload.
- Collection notes.
- Recycling processing.
- Eligible completion.

Do not provide controls for changing saved
unit prices or authoritative final fees.

Do not provide unauthorized reassignment controls.

Do not provide ordinary post-start cancellation
or rescheduling controls.

Handle reassignment and stale access correctly.

If the backend rejects an operation because
ownership changed:

- Stop the unauthorized action.
- Refresh or remove stale private data.
- Show appropriate feedback.

Do not bypass the backend restriction.

---

## 32. Admin Workflow Rules

Implement the approved Admin dashboard.

Support approved management interfaces for:

- Waste categories.
- Operators.
- Service areas.
- Collection requests.
- Recycling centers.
- Analytics.
- Other explicitly approved supporting features.

Follow the permission matrix.

Support approved:

- Create.
- Read.
- Update.
- Activate.
- Deactivate.
- Eligible delete.
- Request approval.
- Request rejection.
- Operator assignment.
- Eligible reassignment.

Use confirmation dialogs for destructive or
high-impact operations.

Explain relevant consequences.

Require rejection reasons where documented.

Do not provide unrestricted status mutation controls.

Do not provide manual successful payment controls.

Do not expose unapproved emergency recovery actions.

Do not allow the UI to bypass master-data
historical reference protection.

Handle backend conflicts and deletion restrictions.

---

## 33. Payment UI Rules

Use the approved SSLCommerz hosted checkout flow.

The backend creates the payment session.

The frontend uses the approved returned checkout
destination.

Do not collect card credentials through custom
application forms.

Do not expose gateway secrets.

Display the authoritative finalized fee.

Do not send a client-controlled amount as
the authoritative payment amount.

Use approved payment initiation idempotency.

Reuse the same operation identity for approved
retries of the same logical initiation.

Do not generate a new idempotency key on every
render or automatic network retry.

Do not initiate competing payment sessions.

Prevent accidental duplicate Pay Now actions.

Frontend button disabling alone is not sufficient
duplicate-payment protection.

Do not implement a fake successful payment button.

Do not enable live payment behavior without
approved configuration.

---

## 34. Payment Result Pages

Support the approved result experiences:

    /payment/success
    /payment/failed
    /payment/cancelled
    /payment/pending

The route name does not prove payment status.

Retrieve authoritative backend payment information.

Enforce the approved authentication and ownership
experience.

Show verified success only after backend confirmation.

Use bounded polling when approved for unresolved
payment outcomes.

Stop polling when appropriate.

Handle temporary verification delays honestly.

Do not mark payment successful because:

- The URL contains success.
- The gateway redirected the browser.
- A query parameter claims success.
- A local UI state changed.

Payment cancellation is not collection request
cancellation.

Allow retry only when the backend confirms
the approved retry eligibility.

Do not offer another payment when an unresolved
attempt may still settle.

---

## 35. Recycling UI Rules

Normal recycling requires verified successful payment.

Display approved recycling eligibility.

Use the actual recorded collected weights.

Support approved recyclable and non-recyclable
quantity inputs.

For every processed item:

    recyclableWeightGrams
      + nonRecyclableWeightGrams
      = actualWeightGrams

Use appropriate frontend validation.

The backend remains authoritative.

Do not allow normal editing of actual collected
weight during recycling.

Use eligible recycling centers where applicable.

Use only approved processing statuses:

    PENDING
    PROCESSED

Display completion eligibility based on the
approved backend response.

Do not mark a request completed optimistically.

Do not provide a bypass for pending waste items.

---

## 36. Notification UI Rules

Use real backend notifications.

Display only the authenticated recipient's records.

Support approved:

- Notification listing.
- Unread count.
- Mark-as-read behavior.
- Notification navigation.

Use normal retrieval and refetching.

Do not invent notification events.

Do not fabricate unread counts.

Do not expose another user's notification records.

Handle notification links safely.

Validate navigation destinations.

Do not add WebSocket infrastructure without approval.

---

## 37. Data Table Standards

Use reusable data table patterns.

Support approved:

- Search.
- Filtering.
- Sorting.
- Pagination.
- Row actions.
- Status badges.
- Empty states.
- Loading states.
- Error states.

Use backend-driven query parameters.

Do not fetch an unrestricted dataset merely to
implement frontend filtering.

Use the approved search debounce.

Preserve relevant filter state appropriately.

Reset pagination when filters change where required.

Use deterministic presentation.

Do not invent unsupported sorting fields.

Do not show misleading total counts.

Make row actions keyboard accessible.

Ensure tables remain usable on mobile devices.

---

## 38. Analytics and Chart Standards

Use Recharts for approved chart presentation.

Consume authoritative backend analytics.

Do not fabricate chart data.

Do not calculate authoritative revenue from
unverified frontend records.

Do not treat estimated waste as collected waste.

Do not classify unprocessed waste as non-recyclable.

Use approved:

- Metric definitions.
- Date ranges.
- Currency units.
- Weight units.
- Reporting timezone.
- Chart labels.

Provide readable:

- Axis labels.
- Legends.
- Tooltips.
- Units.
- Empty states.
- Loading states.
- Error states.

Charts must support Light and Dark Mode.

Charts must remain readable across all accent themes.

Do not rely exclusively on color to distinguish
important chart series.

Provide an appropriate accessible data alternative
where required.

---

## 39. Currency, Weight and Date Presentation

Respect the approved backend units:

    Money: integer poisha
    Weight: integer grams
    Currency: BDT

Convert values for display using tested utilities.

Do not change authoritative stored values.

Do not perform uncontrolled floating-point
financial calculations.

Use the approved currency and weight formatting.

Preserve meaningful decimal precision.

Use Asia/Dhaka for approved user-facing
business schedules and reporting dates.

Do not accidentally shift date-only values through
UTC conversion.

Distinguish:

- Unknown values.
- Zero values.
- Estimated values.
- Actual values.
- Finalized values.

Use clear labels.

Do not represent missing financial information
as a successful zero-value payment.

---

## 40. Image Handling

Use the approved backend-controlled upload flow.

Do not expose Cloudinary API secrets.

Validate approved file restrictions before upload.

Display:

- Image previews.
- Upload progress where available.
- Loading states.
- Validation errors.
- Upload failures.
- Retry controls where appropriate.

Backend validation remains authoritative.

Use appropriate image optimization for public assets.

Do not send private image URLs through unrestricted
shared public optimization caches.

Respect restricted image delivery and expiration.

Do not persist private temporary image URLs
unnecessarily.

Do not expose another user's private images.

Clean up temporary browser object URLs.

Use meaningful alternative text where appropriate.

Do not use unlicensed or misleading imagery.

---

## 41. AI Chatbot UI Rules

Use the approved backend AI assistant endpoint.

Do not call Gemini directly from the browser
using a secret API key.

Support approved:

- User messages.
- Assistant messages.
- Multi-message conversation.
- Loading indicators.
- Error states.
- Retry behavior.
- Accessible input controls.

Follow the approved chatbot access policy.

Do not silently resolve an OPEN access decision.

Treat AI responses as untrusted content.

Render responses safely.

Do not render arbitrary unsanitized HTML.

Do not execute instructions returned by the AI.

Do not allow the chatbot to perform privileged
business mutations.

Do not fabricate AI responses in production.

Do not claim the assistant has access to private
records when it does not.

Do not send unnecessary customer or payment data
to the AI endpoint.

---

## 42. Loading, Empty and Error States

Every relevant data-driven feature must handle:

- Initial loading.
- Successful data.
- Empty data.
- Recoverable errors.
- Authorization errors.
- Unexpected errors.

Use appropriate skeletons and loading indicators.

Avoid unnecessary layout shifts.

Use meaningful empty-state messages.

Provide retry actions when appropriate.

Do not show an empty state while a request is
still loading.

Do not display stale private records after
authorization changes.

Implement approved:

- Not Found experience.
- Server error experience.
- Access Denied experience.
- Unauthorized experience.

Do not hide failures behind indefinite loading.

Do not report success when the backend operation
has failed.

---

## 43. Security Baseline

Follow SECURITY.md.

Never expose:

- Database credentials.
- Better Auth server secrets.
- Google OAuth client secrets.
- SSLCommerz credentials.
- Cloudinary API secrets.
- Gemini API keys.

Only intentionally public configuration may use
public frontend environment variables.

Do not place server secrets in NEXT_PUBLIC variables.

Do not commit real environment files.

Do not log access tokens or private customer data.

Prevent unsafe HTML rendering.

Avoid dangerouslySetInnerHTML unless explicitly
required, reviewed, and safely sanitized.

Validate external navigation destinations.

Do not weaken CSP to resolve theme or component
integration problems.

Do not disable authentication protections to
simplify development.

Do not treat local storage as a secure
credential store.

---

## 44. Performance Standards

Prefer appropriate Server Components.

Avoid unnecessary client-side JavaScript.

Avoid unnecessary API requests.

Use appropriate caching for public data.

Do not publicly cache private user data.

Use query deduplication and appropriate refetching.

Optimize public images.

Lazy-load heavy components when justified.

Avoid unnecessary re-renders.

Avoid excessive animation.

Avoid loading large libraries for trivial features.

Do not prematurely optimize at the cost of
correctness or maintainability.

Do not claim performance improvements without
appropriate measurement.

---

## 45. Mock Data Policy

Mock data is permitted only for approved:

- Unit tests.
- Component tests.
- E2E fixtures.
- Isolated development prototypes.
- Explicitly authorized temporary UI work.

Keep mock data separate from production
application data sources.

Clearly identify mock behavior.

Do not hardcode production:

- Customers.
- Operators.
- Waste categories.
- Service areas.
- Requests.
- Payment records.
- Notifications.
- Dashboard totals.
- Analytics.

Do not introduce a silent fallback from failed
real API requests to fabricated data.

Do not mark a feature fully integrated while
it still depends on mock data.

---

## 46. Dependency Management

Use the approved package manager and lockfile.

Install only dependencies required for the
authorized task.

Before adding a dependency:

1. Confirm its purpose.
2. Check existing repository capabilities.
3. Verify compatibility.
4. Review relevant security concerns.
5. Avoid unnecessary duplication.

Do not install multiple competing UI frameworks.

Do not introduce Redux or another global state
library without an approved requirement.

Do not upgrade unrelated dependencies.

Do not delete the lockfile without justification.

Do not use forced dependency upgrades merely
to remove warnings.

Report significant unresolved security advisories.

---

## 47. Task Execution Workflow

Implement one bounded task at a time.

### Stage 1: Inspect

- Confirm the repository root.
- Inspect Git status.
- Read required documentation.
- Identify the roadmap task.
- Inspect existing components and routes.
- Inspect existing API integration.
- Inspect existing tests.
- Identify backend dependencies.
- Identify unresolved decisions.

### Stage 2: Plan

Prepare a concise task plan containing:

- Task identifier.
- Objective.
- In-scope work.
- Out-of-scope work.
- Affected requirements.
- Relevant ADRs.
- Expected files.
- Required API endpoints.
- Component reuse opportunities.
- Theme requirements.
- Accessibility requirements.
- Responsive requirements.
- Test plan.
- Dependencies.
- Blockers.

Obtain approval for material or ambiguous changes.

Do not request repeated approval for routine
changes already authorized by the task.

### Stage 3: Implement

- Make the smallest complete change.
- Follow the approved design system.
- Reuse appropriate components.
- Follow the API contract.
- Handle loading, empty, and error states.
- Implement accessibility.
- Preserve theme compatibility.
- Add appropriate tests.
- Update affected documentation.

### Stage 4: Verify

Run relevant available:

- Formatting checks.
- Lint checks.
- Type checks.
- Unit tests.
- Component tests.
- Browser tests.
- Accessibility checks.
- Build checks.

Inspect actual results.

### Stage 5: Review

Review the final diff for:

- Correctness.
- Security.
- API contract compliance.
- User experience.
- Accessibility.
- Responsive behavior.
- Theme compatibility.
- Unnecessary complexity.
- Accidental unrelated changes.

### Stage 6: Report

Provide the required task completion report.

Do not automatically proceed to the next task.

---

## 48. Testing Requirements

Use the approved frontend testing stack.

Write relevant tests with each feature.

Do not postpone all testing until the final phase.

### 48.1 Unit Tests

Test applicable:

- Currency formatting.
- Weight formatting.
- Date handling.
- Validation schemas.
- Query parameter construction.
- Status presentation.
- Other meaningful pure utilities.

### 48.2 Component Tests

Test applicable:

- Form validation.
- Loading states.
- Empty states.
- Error states.
- Role-specific controls.
- Action eligibility.
- Theme controls.
- Dialog behavior.
- Keyboard interaction.
- API response handling.

Prefer behavior-focused assertions.

Avoid brittle tests that depend on unnecessary
implementation details.

### 48.3 Browser E2E Tests

Test approved user journeys using Playwright.

Examples:

- Customer registration and login.
- Role-based dashboard navigation.
- Customer request creation.
- Admin approval and assignment.
- Operator scheduling.
- Actual collection recording.
- Payment initiation and verified result.
- Recycling.
- Completion.
- Unauthorized access.
- Logout and private cache cleanup.

Use an isolated compatible backend environment.

Do not run destructive E2E tests against production.

### 48.4 Provider Integration Verification

Distinguish mocked integration tests from real
provider verification.

Do not claim actual Google OAuth, payment,
Cloudinary, or Gemini integration is verified
based only on mocks.

---

## 49. Theme and Responsive Testing

Test all ten resolved visual combinations:

| Mode | Accent |
|---|---|
| Light | Teal |
| Light | Emerald |
| Light | Blue |
| Light | Violet |
| Light | Amber |
| Dark | Teal |
| Dark | Emerald |
| Dark | Blue |
| Dark | Violet |
| Dark | Amber |

Test System Mode separately with both operating
system appearance preferences.

Verify applicable:

- Theme persistence.
- Theme initialization.
- Hydration.
- Contrast.
- Focus visibility.
- Status badge readability.
- Form readability.
- Dialog readability.
- Chart readability.
- Mobile navigation.
- Responsive tables.
- Reduced-motion behavior.

Use risk-based viewport and browser coverage.

Do not require every business E2E scenario to
run in every theme unless specifically justified.

Do not claim visual verification without actually
rendering and inspecting the relevant interface.

---

## 50. Accessibility Testing

Use approved automated accessibility checks
where available.

Also perform applicable manual checks for:

- Keyboard navigation.
- Focus order.
- Focus visibility.
- Dialog focus behavior.
- Form labels.
- Error announcements.
- Contrast.
- Responsive reflow.
- Reduced motion.

Do not treat automated checks as proof of
complete WCAG conformance.

Report checks that could not be executed.

Do not suppress accessibility failures merely
to make a test pass.

---

## 51. Command Execution Rules

Inspect package.json before selecting commands.

Use existing scripts where available.

Typical verification commands may include:

    npm run lint
    npm run typecheck
    npm run test
    npm run test:e2e
    npm run build

These commands are examples.

Do not assume every script already exists.

Do not invent successful command output.

Do not execute arbitrary remote installation
scripts without review.

Do not execute destructive shell commands
without explicit authorization.

Do not access unrelated directories.

Do not use elevated privileges without approval.

---

## 52. Git Workflow

Inspect Git status before editing.

Preserve existing user changes.

Do not overwrite unrelated work.

Keep changes focused on the authorized task.

Use descriptive commit messages.

Suggested prefixes:

    feat:
    fix:
    docs:
    test:
    refactor:
    chore:
    style:
    security:

Do not automatically commit unless authorized.

Do not push without authorization.

Do not force-push.

Do not rewrite Git history.

Do not run git reset --hard or destructive
git clean operations without explicit approval.

Do not switch branches if doing so risks losing
uncommitted work.

Review the final Git diff.

Report the suggested commit message.

---

## 53. Documentation Requirements

Update documentation when approved behavior changes.

Relevant documents may include:

- README.md.
- .env.example.
- docs/UI_GUIDELINES.md.
- docs/API_CONTRACTS.md.
- docs/TEST_CASES.md.
- docs/DECISIONS.md.
- docs/PROGRESS.md.

Do not silently modify mandatory requirements.

Do not change the approved API contract merely
to simplify frontend implementation.

Do not mark proposed decisions accepted without
explicit approval.

Do not mark verification complete without evidence.

Keep task identifiers stable.

Record shared documentation synchronization
requirements.

Do not edit the backend repository merely to
synchronize documentation unless authorized.

---

## 54. Deployment Restrictions

Frontend deployment remains independent.

Do not deploy without explicit authorization.

Do not:

- Change production secrets.
- Expose private environment variables.
- Disable production security.
- Enable unapproved live payment behavior.
- Modify backend deployment configuration.
- Publish private test data.
- Publish sensitive logs.

Verify frontend build and configuration before
claiming deployment readiness.

Do not claim a deployment occurred unless it
actually occurred and was verified.

---

## 55. Prohibited Actions

Never:

- Convert the project into a monorepo.
- Access MongoDB directly.
- Import backend persistence models.
- Reimplement authoritative business logic.
- Add unauthorized user roles.
- Add unauthorized workflow statuses.
- Provide public privileged role selection.
- Store access JWTs in persistent browser storage.
- Expose backend secrets.
- Trust frontend payment success.
- Fabricate successful payments.
- Hardcode production business data.
- Fabricate analytics.
- Bypass backend authorization.
- Hide API failures behind fake data.
- Introduce undocumented API contracts.
- Implement light-only application pages.
- Hardcode one accent into reusable components.
- Replace semantic status meanings with accents.
- Ignore accessibility requirements.
- Modify unrelated repository files.
- Delete user changes.
- Fabricate test results.
- Claim unverified features are complete.

---

## 56. Definition of Done

A frontend task is complete only when all applicable
conditions are satisfied:

- Authorized scope is implemented.
- Approved requirements are satisfied.
- Architecture boundaries are preserved.
- API contract is respected.
- Real integration works where required.
- Authentication behavior is correct.
- Role-specific experience is correct.
- Private data is handled safely.
- Forms are validated.
- Loading states are implemented.
- Empty states are implemented.
- Error states are implemented.
- Light Mode works.
- Dark Mode works.
- System Mode works where applicable.
- All accent themes remain compatible.
- Semantic status meanings are preserved.
- Responsive behavior is verified.
- Accessibility is reviewed.
- Relevant tests exist.
- Required tests pass.
- Lint checks pass.
- Type checks pass.
- Build checks pass.
- Documentation is updated.
- Git diff is reviewed.
- Remaining blockers are disclosed.

Only applicable checks may be marked not applicable,
with a brief reason.

If required integration or verification is unavailable,
do not report the task as fully verified.

---

## 57. Required Task Completion Report

After each implementation task, report:

### Task

- Roadmap task ID.
- Task title.
- Repository.
- Final task status.

Allowed reporting statuses:

    COMPLETED
    IMPLEMENTED_NOT_FULLY_VERIFIED
    PARTIALLY_COMPLETED
    BLOCKED

### Implementation Summary

Explain what was actually implemented.

### Requirements and Decisions

List relevant:

- Requirement references.
- UI specification references.
- API contract references.
- ADR identifiers.
- Test case identifiers.

Use actual documentation identifiers.

### Files Changed

List:

- Created files.
- Modified files.
- Deleted files, if authorized.

### Routes and Components

State:

- Routes created or updated.
- Components created or reused.
- Feature hooks created or updated.

### API Integration

State:

- Endpoints consumed.
- Integration status.
- Real or mocked data source.
- Missing backend dependencies.
- Contract conflicts.

### UI States

Report applicable:

- Loading.
- Empty.
- Error.
- Success.
- Unauthorized.
- Access Denied.

### Theme Verification

Report:

- Light Mode.
- Dark Mode.
- System Mode.
- Accent theme compatibility.
- Semantic color behavior.
- Any unverified combinations.

### Responsive and Accessibility Review

Report:

- Viewports actually checked.
- Keyboard behavior checked.
- Accessibility checks executed.
- Known visual or accessibility limitations.

### Security Review

Summarize:

- Authentication integration.
- Role-specific access.
- Token handling.
- Private cache handling.
- Sensitive data handling.

### Verification Results

For each check, report:

- Actual command.
- PASS, FAIL, NOT_RUN, or NOT_APPLICABLE.
- Relevant result.
- Reason when not executed.

### Outstanding Issues

Report:

- Defects.
- Blockers.
- Unverified assumptions.
- Open decisions.
- Backend dependencies.
- Required owner approvals.

### Documentation

List actual documentation updates.

### Backend Coordination

Explain required backend work or shared
documentation synchronization.

### Git

Report:

- Current working tree status.
- Whether a commit was created.
- Actual commit identifier, if created.
- Suggested commit message, otherwise.

### Next Task

Identify the next eligible roadmap task.

Do not start it automatically.

---

## 58. Final Agent Instruction

Build the approved frontend, not a replacement
architecture.

Work incrementally.

Preserve independent repository boundaries.

Treat the backend as the authoritative source
of business and financial truth.

Build accessible, responsive, theme-compatible
interfaces.

Use real data.

Follow the approved API contract.

Prefer reusable and maintainable components.

When uncertain, inspect actual repository files
and read the approved documentation.

When a material decision is unresolved, report it.

Never hide defects or fabricate completion.

The project owner retains final authority over
scope, architecture, branding, business policy,
security exceptions, and production release.