
# Technical Verification Log

## 1. Purpose

This log records observed BookStack behavior to support
the technical accuracy of the user documentation.

## 2. Test Environments

### 2.1. Public Demo Environment

| Item | Details |
| --- | --- |
| Product | BookStack |
| Environment | Public demo |
| Test date | December 7, 2026 (UTC+7) |
| Product version | Not confirmed |
| Operating system | Windows 10 |
| Browser | Google Chrome |
| User account | Admin |
| Test method | Manual functional testing |
| Evidence | Screenshots captured during testing |

### 2.2. Local Deployment Environment

| Item | Details |
| --- | --- |
| Product | BookStack |
| Environment | Local Docker deployment |
| Test date | December 7, 2026 (UTC+7) |
| Product version | v26.09.3 |
| Database | MariaDB 11.8.10 |
| Docker Engine | 28.4.0 |
| Docker Compose | v2.39.4-desktop.1 |
| Operating system | Windows 10 |
| Browser | Google Chrome |
| User account | Admin |
| Application URL | http://localhost:6875 |
| Test method | Manual functional testing |

For additional deployment details, see the
[Deployment Verification Log](deployment-verification-log.md).

## 3. Test Scenarios

### 3.1. Employee Onboarding Documentation

An engineering department needs an internal knowledge
base to support employee onboarding.

The following content structure was created in the
public demo environment:

- Shelf: Engineering Department
  - Book: Employee Onboarding
    - Chapter: Environment Setup
      - Page: Install Git

The page content was used as sample data to test
BookStack functionality.

### 3.2. Direct Page Creation

A separate content structure was created in the
local BookStack deployment:

- Book: Deployment Verification
  - Page: Persistence Test

This scenario verifies that a page can be created
directly within a book without requiring a chapter.

## 4. Verification Results

### 4.1. Content Management

| ID | Test case | Observed result | Environment | Status |
| --- | --- | --- | --- | --- |
| TV-001 | Create an empty shelf | The shelf exists without assigned books. | Public demo | PASS |
| TV-002 | Create a book from a shelf | The new book is associated with the shelf. | Public demo | PASS |
| TV-003 | Create an empty book | The book exists without chapters or pages. | Public demo | PASS |
| TV-004 | Create a page directly within a book without a chapter | The Persistence Test page was created directly within the Deployment Verification book. | Local v26.09.3 | PASS |
| TV-005 | Create a chapter | The chapter appears within the book and its navigation. | Public demo | PASS |
| TV-006 | Create a page within a chapter | The page appears within the chapter. | Public demo | PASS |
| TV-007 | Save page content | The saved content is displayed. | Public demo | PASS |
| TV-008 | Navigate to a page | The page appears in Book Navigation. | Public demo | PASS |
| TV-009 | Inspect the initial revision | The new page displays Revision #1. | Public demo | PASS |

### 4.2. Page Editing and Revision Management

| ID | Test case | Observed result | Environment | Status |
| --- | --- | --- | --- | --- |
| TV-010 | Edit and save a page | The modified page is saved successfully. | Public demo | PASS |
| TV-011 | Verify updated content | The added troubleshooting section is displayed. | Public demo | PASS |
| TV-012 | Inspect revision number | The revision number increases from #1 to #2. | Public demo | PASS |
| TV-013 | Access revision history | The Page Revisions screen is displayed. | Public demo | PASS |
| TV-014 | View revision metadata | The history displays revision numbers, authors, dates, editor types, and changelogs. | Public demo | PASS |
| TV-015 | Identify the current revision | Revision #2 is marked as Current Version before restoration. | Public demo | PASS |
| TV-016 | Compare revision changes | Added content is highlighted in green. | Public demo | PASS |
| TV-017 | Preview an older revision | Revision #1 is displayed without the added troubleshooting section. | Public demo | PASS |
| TV-018 | Restore an older revision | The original page content is restored. | Public demo | PASS |
| TV-019 | Inspect post-restore revision | Restoring Revision #1 creates Revision #3. | Public demo | PASS |
| TV-020 | Inspect revision history after restoration | Revisions #1, #2, and #3 remain available, with Revision #3 marked as Current Version. | Public demo | PASS |

### 4.3. Search

| ID | Test case | Observed result | Environment | Status |
| --- | --- | --- | --- | --- |
| TV-021 | Search by page title | Searching for "Install Git" returns the expected page. | Public demo | PASS |
| TV-022 | Search by page content | Searching for "PowerShell" returns the page containing that term. | Public demo | PASS |

## 5. Key Technical Findings

### 5.1. Content Hierarchy

BookStack allows content to be organized through
shelves, books, chapters, and pages.

An empty shelf, book, or chapter can exist before
its content is added.

Two page organization structures were verified.

**Page within a chapter:**

    Engineering Department (Shelf)
    └── Employee Onboarding (Book)
        └── Environment Setup (Chapter)
            └── Install Git (Page)

**Page directly within a book:**

    Deployment Verification (Book)
    └── Persistence Test (Page)

The second scenario confirms that a chapter is
not required when creating a page within a book.

### 5.2. Page Creation and Editing

Creating a page establishes its initial revision.

Editing and saving the tested page resulted in
a new revision containing the updated content.

In the public demo test, the revision number
increased from Revision #1 to Revision #2.

### 5.3. Revision Comparison and Preview

The Changes action displayed newly added content
highlighted in green.

The Preview action displayed the selected
historical page content.

Different revision numbers were observed in the
breadcrumb and Details panel during revision
comparison and preview.

The underlying identifier mechanism was not
independently verified.

### 5.4. Revision Restoration

Restoring an older revision creates a new revision
containing the restored content.

In this test:

- Revision #1 contained the original page content.
- Revision #2 contained an additional troubleshooting
  section.
- Restoring Revision #1 created Revision #3.
- Revision #3 contained the original content.
- Revision #3 became the current version.
- Revisions #1 and #2 remained available.

The revision history displayed the following
changelog for Revision #3:

    Restored from #87; Initial publish

### 5.5. Search Behavior

The tested global search queries returned results
matching page titles and page content.

Search results displayed:

- Matching page titles.
- Parent book and chapter information.
- Content excerpts.
- Highlighted search terms.
- Result counts.

Advanced search options were observed but were
not independently tested.

### 5.6. Revision History Limitations

The Page Revisions interface states that revision
access and restoration depend on user permissions.

It also states that older revisions may be
automatically deleted depending on system
configuration.

These conditions were identified through the
interface but were not independently tested.

The observed retention of previous revisions
does not establish that revisions are retained
indefinitely.

## 6. Evidence Inventory

The following evidence was collected during
functional testing:

| Evidence | Related verification |
| --- | --- |
| Empty shelf screenshot | TV-001 |
| Book creation and shelf association screenshot | TV-002, TV-003 |
| Chapter creation screenshot | TV-005 |
| Initial published page screenshot | TV-006, TV-007, TV-008, TV-009 |
| Updated page screenshot | TV-010, TV-011, TV-012 |
| Page Revisions screenshot | TV-013, TV-014, TV-015 |
| Revision comparison screenshot | TV-016 |
| Historical revision preview screenshot | TV-017 |
| Restored page screenshot | TV-018, TV-019 |
| Revision history after restoration screenshot | TV-020 |
| Search by page title screenshot | TV-021 |
| Search by page content screenshot | TV-022 |
| Local Persistence Test page screenshot | TV-004 |
| Local System Version screenshot | Local environment identification |

Screenshots may be organized and linked separately
as supporting evidence.

## 7. Verification Summary

| Status | Count |
| --- | ---: |
| PASS | 22 |
| FAIL | 0 |
| NOT TESTED | 0 |
| Total | 22 |

### Environment Breakdown

| Environment | Passed checks |
| --- | ---: |
| Public demo | 21 |
| Local BookStack v26.09.3 | 1 |
| Total | 22 |

TV-004 was verified separately using the local
BookStack v26.09.3 deployment.

All other checks in this log were performed using
the public demo, whose product version was not
confirmed.

The results represent individual verification
checks and observations, not 22 independent
product features.

## 8. Limitations

- Testing was conducted using administrator accounts.
- Behavior under restricted user permissions was
  not tested.
- The exact BookStack version of the public demo
  was not confirmed.
- Public demo results have not all been reproduced
  on the local deployment.
- Revision retention policies were not tested.
- Historical revision deletion was not tested.
- The underlying mechanism responsible for different
  revision identifiers was not independently verified.
- Search filters and ranking behavior were not tested.
- The sample Git installation procedure was not
  independently verified.
- The non-mutating behavior of revision preview was
  not separately verified.
- These results do not represent comprehensive
  software testing or independent documentation
  usability testing.

## 9. Documentation Impact

The verified behavior supports the development of:

| Document ID | Document | Related verification |
| --- | --- | --- |
| DOC-001 | Getting Started with BookStack | TV-001 through TV-009, TV-021, TV-022 |
| DOC-002 | Create and Organize Content | TV-001 through TV-008 |
| DOC-003 | Edit and Restore Page Revisions | TV-009 through TV-020 |
| DOC-004 | Search Content | TV-021, TV-022 |

Future documentation updates must account for
product version changes, additional verification
results, and reader feedback.

## 10. Related Documents

- [Audience Analysis](../research/audience-analysis.md)
- [Documentation Plan](../research/documentation-plan.md)
- [Friction Log](../research/friction-log.md)
- [Deployment Verification Log](deployment-verification-log.md)

## 11. Revision History

| Date | Change |
| --- | --- |
| December 7, 2026 | Recorded initial public demo verification results. |
| December 7, 2026 | Verified TV-004 using local BookStack v26.09.3, added environment-specific results, updated the evidence inventory, and revised the verification summary. |
