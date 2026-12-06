
# Product Discovery Friction Log

## 1. Purpose

This log records observations from hands-on BookStack
exploration and identifies opportunities to improve
the user experience through documentation.

It captures both positive experiences and potential
points of confusion.

## 2. Research Context

| Item | Details |
| --- | --- |
| Product | BookStack |
| Environment | Public demo |
| Test date | December 7, 2026 (UTC+7) |
| Account | Admin |
| Method | Guided, hands-on product exploration |
| Product version | Not confirmed |

### User Goal

Create, organize, maintain, recover, and retrieve
internal employee onboarding documentation.

### Scenario

An engineering department uses BookStack to manage
its internal knowledge base.

The following content structure was created:

- Shelf: Engineering Department
  - Book: Employee Onboarding
    - Chapter: Environment Setup
      - Page: Install Git

## 3. User Journey Observations

| Step | User task | Observation | Assessment |
| --- | --- | --- | --- |
| 1 | Access BookStack | The Books screen is accessible after login. | Positive |
| 2 | Create a shelf | The empty shelf provides actions to create or assign books. | Positive |
| 3 | Create a book | The new book is associated with the selected shelf. | Positive |
| 4 | Organize content | Shelves, books, chapters, and pages introduce multiple content levels. | Potential friction |
| 5 | Create a page | A success notification confirms page creation. | Positive |
| 6 | Edit a page | Updated content is displayed and the revision number increases. | Positive |
| 7 | Access revision history | Revision metadata and available actions are displayed. | Positive |
| 8 | Compare revisions | Added content is highlighted in green. | Positive |
| 9 | Identify a revision | The breadcrumb and Details panel display different revision numbers. | Potential friction |
| 10 | Preview a revision | The historical page content is displayed. | Positive |
| 11 | Restore a revision | Restoration creates a new revision containing older content. | Potential friction |
| 12 | Find historical content | The interface states that revision availability depends on system configuration. | Potential friction |
| 13 | Search for content | Search returns matching page titles and page content. | Positive |

## 4. Detailed Findings

### FL-001: Content Hierarchy

**Observation**

BookStack organizes content through shelves, books,
chapters, and pages.

The book interface offers actions to create a page
or add a chapter.

**Potential friction**

New users may be uncertain about which content
levels are required and which are optional.

**Potential impact**

Users may create unnecessary content levels or
organize information inconsistently.

**Documentation response**

- Explain the content hierarchy.
- Distinguish required and optional content levels.
- Provide an example of departmental documentation.
- Verify direct page creation within a book before
  documenting the procedure.

**Related verification:** TV-001 through TV-008.

**Target documents:** DOC-001, DOC-002.

**Priority:** High.

### FL-002: Revision Identifier Ambiguity

**Observation**

During revision comparison, the breadcrumb displayed
"Revision #88 Changes", while the Details panel
displayed "Revision #2".

During preview, the breadcrumb displayed
"Revision #87", while the Details panel displayed
"Revision #1".

**Potential friction**

Users may be uncertain about which number identifies
the revision they want to review or restore.

**Potential impact**

Users may misinterpret revision identifiers when
following documentation.

**Documentation response**

- Use the revision number displayed in the history table.
- Include a screenshot identifying the correct row.
- Avoid explaining the underlying identifier mechanism
  until it has been verified.

**Product improvement opportunity**

Investigate whether the different identifiers need
clearer labels in the interface.

**Related verification:** TV-014, TV-016, TV-017.

**Target document:** DOC-003.

**Priority:** Medium.

### FL-003: Revision Restoration Behavior

**Observation**

Restoring Revision #1 created Revision #3 containing
the original page content.

Revisions #1 and #2 remained available in the
revision history after restoration.

**Potential friction**

Users may expect restoration to return the page
to Revision #1 rather than create a new revision.

**Potential impact**

Users may misunderstand the result of restoration
or believe that the operation failed.

**Documentation response**

- Explain the restoration behavior before the procedure.
- Describe the expected result after restoration.
- Provide a before-and-after revision example.
- Explain that previous revisions remained available
  in the tested scenario.

**Related verification:** TV-018, TV-019, TV-020.

**Target document:** DOC-003.

**Priority:** High.

### FL-004: Revision Availability and Permissions

**Observation**

The Page Revisions interface states that restoration
depends on user permissions and that old revisions
may be automatically deleted depending on system
configuration.

**Potential friction**

Users may assume every historical revision is
always available and recoverable.

**Potential impact**

Users may rely on revision history as a permanent
recovery mechanism.

**Documentation response**

- Explain permission requirements and retention limitations.
- Avoid guaranteeing permanent revision availability.
- Distinguish revision restoration from system backup
  and recovery.

**Verification status**

The limitations were identified through the interface.
Restricted-user behavior and retention policies have
not been independently tested.

**Target documents:** DOC-003, DOC-005, DOC-008.

**Priority:** High.

## 5. Documentation Improvement Backlog

| ID | Improvement | Target | Status |
| --- | --- | --- | --- |
| FL-001 | Explain content hierarchy and optional levels | DOC-001, DOC-002 | Open |
| FL-002 | Clarify revision identification | DOC-003 | Open |
| FL-003 | Explain restoration results | DOC-003 | Open |
| FL-004 | Document permission and retention limitations | DOC-003, DOC-005, DOC-008 | Open |

## 6. Research Limitations

- Exploration was conducted using an administrator account.
- The workflow was completed with guidance.
- No independent usability testing was conducted.
- No external user feedback was collected.
- Potential friction points are analytical findings,
  not confirmed problems experienced by actual users.
- Priorities are provisional and require further validation.

## 7. Follow-up

The identified documentation opportunities will be
addressed during drafting and technical review.

Their effectiveness should be evaluated through
subsequent documentation usability testing.

## 8. Related Documents

- [Audience Analysis](audience-analysis.md)
- [Documentation Plan](documentation-plan.md)
- [Technical Verification Log](../quality/verification-log.md)

## 9. Methodological Reference

Docs for Developers: An Engineer's Field Guide to
Technical Writing, Second Edition.

Chapter 1: Understanding Your Audience.
Section: Creating a Friction Log.
