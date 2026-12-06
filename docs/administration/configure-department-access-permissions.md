
# Configure Department Access Permissions

This guide shows administrators how to configure
department-specific access restrictions in BookStack.

The example separates Engineering documentation
from Human Resources documentation and provides
different access levels for editors and viewers.

## Prerequisites

- A running BookStack instance.
- An administrator account.
- Custom roles for Engineering Editor and
  Engineering Viewer.
- Test accounts assigned to the corresponding roles.
- An understanding of organizational access requirements.

See [Manage Users and Roles](manage-users-and-roles.md)
if the required roles have not been created.

Use fictional content when testing access restrictions.

## 1. Understand Permission Scope

BookStack provides two relevant levels of
access configuration.

| Permission level | Purpose |
| --- | --- |
| Role permissions | Define default user capabilities. |
| Content-level permissions | Customize access to specific content. |

Content-level permissions allow administrators
to apply different access rules to different
parts of the knowledge base.

## 2. Define Access Requirements

Consider an organization with two departments:

- Engineering
- Human Resources

Engineering employees need access to technical
documentation but must not access restricted
HR documentation.

### Intended Permission Matrix

| Capability | Admin | Engineering Editor | Engineering Viewer |
| --- | --- | --- | --- |
| View Engineering content | Allow | Allow | Allow |
| Update Engineering pages | Allow | Allow | Deny |
| Create Engineering content | Allow | Deny | Deny |
| Delete Engineering content | Allow | Deny | Deny |
| View HR content | Allow | Deny | Deny |
| Update HR content | Allow | Deny | Deny |
| Manage users | Allow | Deny | Deny |

This example keeps HR documentation accessible
only to the administrator.

A production organization may require additional
HR-specific roles.

## 3. Prepare the Content Structure

Create two separate books:

    Engineering Knowledge Base
    └── Technical Procedures

    HR Knowledge Base
    └── Internal HR Policies

Add fictional content to each page.

Use distinct keywords in the two pages so
that access can also be evaluated through search.

Do not use actual employee records or
confidential organizational information.

## 4. Configure Engineering Book Permissions

1. Sign in as an administrator.
2. Open the Engineering Knowledge Base book.
3. Select **Permissions**.
4. Use **Override permissions for role** to
   select Engineering Editor.
5. Configure viewing and updating permissions.
6. Leave creation and deletion permissions
   ungranted.
7. Add an override for Engineering Viewer.
8. Grant viewing permission only.
9. Review the Everyone Else configuration.
10. Save the changes.

For this isolated test scenario, disable
**Inherit defaults** in the Everyone Else row
and leave its permissions ungranted.

This establishes a restrictive baseline
for roles without an explicit override.

Review the effects on other users before
applying this approach to existing content.

### Expected Engineering Access

Engineering Editor should be able to view
and update authorized pages.

Engineering Viewer should be able to view
authorized pages without modifying them.

Book-level permissions can affect the
chapters and pages contained in the book.

Review child content for existing permission
overrides.

## 5. Configure HR Book Permissions

1. Open the HR Knowledge Base book.
2. Select **Permissions**.
3. Review any existing custom permission rules.
4. Locate the Everyone Else row.
5. Disable **Inherit defaults**.
6. Leave its permissions ungranted.
7. Ensure that no explicit permission override
   grants Engineering Editor or Engineering Viewer
   access to the book.
8. Save the changes.

The built-in administrator role retains access.

This configuration is intended to prevent
ordinary test accounts from accessing the
HR Knowledge Base.

Inspect all child chapters and pages for
existing rules that could grant additional access.

## 6. Understand Permission Inheritance

Permissions configured at book or chapter level
normally apply to descendant content unless
more specific rules change the effective access.

For example:

    Engineering Knowledge Base
    [Book-level permissions]
        |
        +-- Chapter A
        |   └── Page A
        |
        └── Chapter B
            └── Page B

Review individual chapter and page permissions
when exceptions are required.

### Shelf Permission Limitation

A shelf is not an automatic permission
boundary for its books.

Books can appear on multiple shelves.

Restricting a shelf does not automatically
restrict every book associated with it.

Configure the books themselves or deliberately
copy the shelf permissions to the associated
books, then review the resulting access.

## 7. Verify Engineering Editor Access

Use a separate browser session to avoid
interfering with the administrator session.

1. Sign in as Engineering Editor.
2. Open the Engineering Knowledge Base.
3. Open Technical Procedures.
4. Modify the test page.
5. Save the changes.
6. Confirm that the new content is displayed.
7. Attempt to open the HR Knowledge Base.
8. Attempt to access the restricted HR page
   using its direct URL.
9. Search for a unique keyword from the HR page.

Expected results:

- Engineering content is accessible.
- Engineering page updates are permitted.
- Restricted HR content cannot be accessed.
- Restricted HR content is not returned
  to the unauthorized user through search.

Record actual results separately.

## 8. Verify Engineering Viewer Access

1. Sign in as Engineering Viewer.
2. Open the Engineering Knowledge Base.
3. Open Technical Procedures.
4. Confirm that the content is visible.
5. Check whether editing actions are available.
6. Attempt to access the page editing URL.
7. Attempt to access the HR Knowledge Base.
8. Search for a unique keyword from the HR page.

Expected results:

- Engineering content is accessible.
- Engineering page editing is denied.
- Restricted HR content is inaccessible.
- Restricted HR content does not appear
  in search results.

Do not treat a hidden action button as
sufficient evidence of access enforcement.

## 9. Access Verification Matrix

Use this matrix to record actual access
control results.

| ID | Account | Test | Expected result | Status |
| --- | --- | --- | --- | --- |
| CP-001 | Editor | View Engineering page | Allowed | Not tested |
| CP-002 | Editor | Update Engineering page | Allowed | Not tested |
| CP-003 | Editor | Open HR book | Denied | Not tested |
| CP-004 | Editor | Open HR page directly | Denied | Not tested |
| CP-005 | Editor | Search for HR content | No restricted results | Not tested |
| CP-006 | Viewer | View Engineering page | Allowed | Not tested |
| CP-007 | Viewer | Edit Engineering page | Denied | Not tested |
| CP-008 | Viewer | Open HR book | Denied | Not tested |
| CP-009 | Viewer | Open HR page directly | Denied | Not tested |
| CP-010 | Viewer | Search for HR content | No restricted results | Not tested |
| CP-011 | Admin | Access both books | Allowed | Not tested |

Update the Status column only after
executing each test.

## 10. Troubleshooting

### A user can access restricted content

Review:

- All roles assigned to the account.
- Default asset permissions.
- The book's custom permissions.
- Chapter and page permission overrides.
- Everyone Else configuration.

An unexpected grant can result from another
applicable role or a more specific rule.

### A user cannot access required content

Confirm that the account has the intended role
and review permissions on the affected content
and its parent items.

Restore only the access required for the
user's responsibilities.

### Shelf permissions do not restrict a book

Review the permissions of the book itself.

Do not assume that shelf membership
automatically establishes access restrictions.

### Revision history is unavailable

Check the role-level revision viewing permission.

Revision access is configured separately from
ordinary page viewing in recent BookStack versions.

## 11. Security Considerations

- Apply the principle of least privilege.
- Keep public access disabled when unnecessary.
- Review permissions whenever users change roles.
- Review access after moving or copying content.
- Test both permitted and prohibited actions.
- Protect administrator credentials.
- Use fictional data during permission testing.

### Uploaded Images

Page access restrictions should not be treated
as comprehensive protection for uploaded images.

Review BookStack's image storage and security
configuration before uploading sensitive material.

## 12. Verification Status and Limitations

This document targets the local BookStack
v26.09.3 deployment.

Previous user management testing confirmed
that Engineering Editor could:

- Authenticate successfully.
- View an administrator-created page.
- Update the page.
- Be denied access to user administration.

The department-specific configuration described
in this guide was developed using official
BookStack documentation.

Content-level permission enforcement,
permission inheritance, restricted search,
and Viewer behavior have not been independently
tested in this project.

The access matrices describe intended behavior,
not completed test results.

This guide must undergo technical verification
before being used for production access control.

## 13. Related Documentation

- [Manage Users and Roles](manage-users-and-roles.md)
- [Create and Organize Content](../user-guide/create-and-organize-content.md)
- [Search Content](../user-guide/search-content.md)

## 14. References

- [BookStack Roles and Permissions](https://www.bookstackapp.com/docs/user/roles-and-permissions/)
- [BookStack Organising Content](https://www.bookstackapp.com/docs/user/organising-content/)
- [BookStack Release v26.05](https://www.bookstackapp.com/blog/bookstack-release-v26-05/)
