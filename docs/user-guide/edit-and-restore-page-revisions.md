

[Tiếng Việt](../vi/user-guide/edit-and-restore-page-revisions.md)
# Edit and Restore Page Revisions

BookStack stores page revisions so you can review
content changes and recover earlier versions of
your documentation.

Use this guide to edit a page, inspect its revision
history, compare changes, and restore an older
revision.

## Prerequisites

Before you begin, make sure you have:

- Access to a BookStack instance.
- An existing page.
- Permission to edit the page.
- Permission to access and restore page revisions.

Available revision actions depend on your
assigned permissions.

## 1. Edit a Page

1. Open the page you want to update.
2. Select **Edit** from the Actions panel.
3. Modify the page content in the editor.
4. Save the page.

BookStack displays the updated content and
records a new revision.

Check the revision number in the Details panel
to verify that the update has been recorded.

## 2. View Revision History

1. Open the page.
2. Select **Revisions** from the Actions panel.

The Page Revisions screen displays the available
revisions and their associated information.

| Information | Description |
| --- | --- |
| Revision number | The revision's sequence number within the page history. |
| Page Name / Editor Type | The page name and editor used for the revision. |
| Created By / Revision Date | The author and creation date of the revision. |
| Changelog | A description of the change, when available. |
| Current Version | Identifies the active version of the page. |

Depending on your permissions and the selected
revision, the following actions may be available:

| Action | Purpose |
| --- | --- |
| Changes | Inspect content changes. |
| Preview | View an older revision without restoring it. |
| Restore | Recover content from an older revision. |
| Delete | Remove a historical revision. |

## 3. Compare Revision Changes

Use revision comparison to inspect changes
made during a page update.

1. Open **Revisions**.
2. Locate the revision you want to inspect.
3. Select **Changes**, if available.
4. Review the highlighted content.

Added content is highlighted in green.

For example, if a troubleshooting section
was added to a page, the comparison view
highlights the newly added text.

Use the revision number in the Page Revisions
table when selecting a revision. Numbers
displayed in the URL or breadcrumb may differ.

## 4. Preview an Older Revision

Preview a revision before restoring it to
confirm that it contains the required content.

1. Open **Revisions**.
2. Locate the historical revision.
3. Select **Preview**.
4. Review the page content.
5. Return to the Page Revisions screen.

Confirm that the selected revision contains
the information you want to recover.

## 5. Restore an Older Revision

Restoring a revision replaces the current page
content with content from the selected revision
and records a new revision.

Before restoring, review the historical content
to avoid unintentionally replacing useful changes.

1. Open **Revisions**.
2. Locate the revision you want to restore.
3. Select **Preview** to review its content.
4. Return to the Page Revisions screen.
5. Select **Restore** for the required revision.
6. Complete any confirmation presented by
   your BookStack instance.
7. Review the restored page.

The page displays the restored content.

Check the Details panel and revision history
to verify that a new revision has been recorded.

## 6. Understand Restoration Behavior

Consider a page with the following revision history:

| Revision | Content |
| --- | --- |
| #1 | Original installation instructions. |
| #2 | Installation instructions with an added troubleshooting section. |

If you restore Revision #1, BookStack creates
a new revision containing the original content.

    Revision #1: Original content
         |
         v
    Revision #2: Updated content
         |
         | Restore Revision #1
         v
    Revision #3: Restored original content

After restoration, Revision #3 becomes the
current version.

Restoration does not reset the revision number
to that of the selected historical revision.

In the tested scenario, Revisions #1 and #2
remained available after restoration.

## 7. Verify the Restoration

After restoring a revision:

1. Confirm that the page displays the intended content.
2. Open **Revisions**.
3. Locate the new revision.
4. Confirm that it is marked **Current Version**.
5. Review the changelog for restoration information.

If you restored the wrong content, locate and
preview the required revision before performing
another restoration.

## Revision History Limitations

Revision history is not a permanent backup system.

- Access to historical revisions depends on permissions.
- Older revisions may be removed automatically,
  depending on system configuration.
- A revision that is no longer available cannot
  be restored through the Page Revisions screen.

For system-level data recovery, contact your
BookStack administrator.

## Troubleshooting

### The Revisions action is unavailable

Your account may not have permission to access
revision history.

Contact your administrator to confirm your access.

### The required revision is missing

The revision may have been removed manually or
through the configured retention policy.

Contact your administrator to determine whether
another recovery option is available.

### The revision number increased after restoration

This is expected behavior. BookStack records
the restored content as a new revision.

### The restored content is incorrect

Review the available historical revisions using
**Preview**, identify the required content,
and restore the appropriate revision.

## Additional Resources

- [Roles and Permissions](https://www.bookstackapp.com/docs/user/roles-and-permissions/)
- [Revision Limit Configuration](https://www.bookstackapp.com/docs/admin/other-config/#revision-limit)
- [Backup and Restore](https://www.bookstackapp.com/docs/admin/backup-restore/)
