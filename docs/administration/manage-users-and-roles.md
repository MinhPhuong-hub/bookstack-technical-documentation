
# Manage Users and Roles

This guide shows administrators how to create
user accounts, configure roles, assign permissions,
and verify user access in BookStack.

## Prerequisites

- A running BookStack instance.
- An administrator account.
- An understanding of the access requirements
  for each user.
- A configured email service if user invitations
  will be sent by email.

This guide assumes that BookStack uses local
email and password authentication.

## 1. Understand Users, Roles, and Permissions

BookStack uses role-based access control (RBAC)
to manage user capabilities.

| Term | Description |
| --- | --- |
| User | An individual account used to authenticate and access BookStack. |
| Role | A collection of permissions assigned to users. |
| Permission | An authorization to perform a specific action. |
| Authentication | Verification of a user's identity. |
| Authorization | Determination of which actions a user may perform. |

A user can have multiple roles.

Permissions granted through multiple roles are
cumulative. Assigning an additional role may
therefore grant capabilities beyond those
provided by the user's original role.

## 2. Understand Permission Types

### System Permissions

System permissions control application-wide
capabilities, such as:

- Managing application settings.
- Managing users.
- Managing roles and permissions.

Grant administrative permissions only to
authorized personnel.

### Asset Permissions

Asset permissions define the default actions
that users can perform on content.

Examples include:

- Viewing content.
- Creating content.
- Updating content.
- Deleting content.

Some permissions distinguish between content
owned by the user and content owned by others.

Content-level permissions can override applicable
default asset permissions.

## 3. Plan User Access

Consider an organization that needs employees
with different documentation responsibilities.

The following roles provide an example
access control model.

| Capability | Admin | Engineering Editor | Engineering Viewer |
| --- | --- | --- | --- |
| View content | Yes | Yes | Yes |
| Update pages | Yes | Yes | No |
| Create content | Yes | No | No |
| Delete content | Yes | No | No |
| Manage users | Yes | No | No |
| Manage roles | Yes | No | No |
| Manage application settings | Yes | No | No |

These are intended permissions for the example.

Department-specific content restrictions require
additional content-level configuration.

## 4. Create a Custom Role

1. Sign in as an administrator.
2. Open **Settings**.
3. Select **Roles**.
4. Select the action to create a new role.
5. Enter a descriptive role name.
6. Enter a description of the role's purpose.
7. Configure the required System Permissions.
8. Configure the required Asset Permissions.
9. Save the role.

The new role should appear in the Roles list.

### Example: Engineering Editor

| Field | Value |
| --- | --- |
| Role name | Engineering Editor |
| Description | Engineering employees who can view and update authorized documentation. |

Grant the permissions required to view shelves,
books, chapters, and pages.

Grant permission to update pages, including
pages owned by other users.

Do not grant content creation, deletion,
or administrative permissions unless required.

### Example: Engineering Viewer

| Field | Value |
| --- | --- |
| Role name | Engineering Viewer |
| Description | Engineering employees with read-only access to authorized documentation. |

Grant the permissions required to view shelves,
books, chapters, and pages.

Do not grant content creation, modification,
deletion, or administrative permissions.

Review additional permissions before saving
either role.

In BookStack v26.09.3, revision history access
also has a separate role-level permission.
Configure it according to organizational needs.

## 5. Create a User Account

1. Open **Settings**.
2. Select **Users**.
3. Select **Add New User**.
4. Enter the user's name.
5. Enter a unique email address.
6. Configure the account password or invitation.
7. Assign the appropriate role, if available
   during account creation.
8. Save the account.

The new user appears in the Users list.

### Example Accounts

| Name | Email | Intended role |
| --- | --- | --- |
| Engineering Editor | editor@example.com | Engineering Editor |
| Engineering Viewer | viewer@example.com | Engineering Viewer |

These email addresses are fictional and
are intended for local testing only.

### Password and Invitation Options

When creating a user, BookStack can send an
email invitation or allow an administrator
to set the initial password directly.

If email delivery is not configured, disable
the invitation option and set a password
manually.

Use a unique, strong password for each account.

Do not publish account passwords in documentation.

## 6. Assign a Role to an Existing User

1. Navigate to **Settings > Users**.
2. Select the user you want to modify.
3. Locate the user's role configuration.
4. Select the required role.
5. Review and remove any unnecessary roles.
6. Save the changes.

BookStack displays a confirmation message:

    User successfully updated

Return to the Users list and confirm that
the intended role appears beside the account.

Do not remove administrative roles from the
account responsible for managing the system.

## 7. Verify User Permissions

Do not rely solely on the role configuration
or the presence of interface actions.

Test access using the actual user account.

### 7.1. Verify Editor Access

1. Open a separate browser session.
2. Sign in using the Engineering Editor account.
3. Open a page owned by another user.
4. Confirm that the page is accessible.
5. Select **Edit**.
6. Modify the page content.
7. Save the page.
8. Confirm that the updated content is displayed.

For example, add the following sentence to a
test page:

    This content was updated by the Engineering Editor account.

The page Details panel should identify
Engineering Editor as the user who updated
the page.

### 7.2. Verify Administrative Access Restrictions

While signed in as Engineering Editor,
navigate directly to:

    http://localhost:6875/settings/users

Replace localhost:6875 with the address of
your BookStack instance when necessary.

The account should not be allowed to access
the user administration screen.

During testing, BookStack displayed:

    You do not have permission to access
    the requested page.

A hidden Settings menu alone is not sufficient
evidence that administrative access is denied.

### 7.3. Verify Viewer Access

For the proposed read-only role:

1. Sign in using the Engineering Viewer account.
2. Open an accessible test page.
3. Confirm that its content is displayed.
4. Check that editing actions are unavailable.
5. Attempt to access the known editing URL.
6. Attempt to access the user administration page.

The intended result is that the Viewer can
read authorized content but cannot edit it
or access user administration.

This verification procedure is proposed.
Viewer access was not independently tested
during the recorded project.

## 8. Manage Existing Roles

To change an existing role:

1. Navigate to **Settings > Roles**.
2. Select the role.
3. Review its assigned permissions.
4. Apply the required changes.
5. Save the role.
6. Verify the affected user accounts.

Changes to a role may affect every user
assigned to that role.

Review the impact before modifying a shared
role in an operational environment.

## 9. Troubleshooting

### A user has no assigned role

Open the user account in Settings > Users
and check its role configuration.

Assign the intended role and save the account.

During testing, two newly created accounts
initially appeared without role names in
the Users list.

After role assignment, the corresponding
role names became visible.

### A user cannot access required content

Check:

- Whether the account has the intended role.
- Whether the role grants viewing permission.
- Whether content-level permissions restrict access.

### A user has unexpected permissions

Review all roles assigned to the account.

Remove unnecessary roles and check any
applicable content-level permissions.

Because role permissions are cumulative,
an additional role may grant unexpected access.

### A user cannot access revision history

Check the separate revision viewing
permission in the user's role configuration.

Revision history access may differ from
ordinary page viewing access.

### User invitation email is not delivered

Confirm that email delivery is configured.

For local testing, an administrator can
create an account using a manually assigned
password instead of an email invitation.

## 10. Security Considerations

Follow the principle of least privilege.

- Grant only the permissions required for
  a user's responsibilities.
- Avoid unnecessary administrator access.
- Review all assigned roles.
- Test permitted and prohibited actions.
- Protect account credentials.
- Keep public access disabled when it is
  not required.
- Review content-level permissions separately.

## 11. Verification and Limitations

The following behaviors were observed on
local BookStack v26.09.3:

- Two custom roles were created and assigned.
- Two test user accounts were created.
- Role names appeared in the Users list
  after assignment.
- Engineering Editor authenticated successfully.
- Engineering Editor accessed a page created
  by the administrator.
- Engineering Editor updated and saved the page.
- The update was attributed to Engineering Editor.
- Access to user administration was denied
  for Engineering Editor.

The following areas require further testing:

- Engineering Viewer authentication.
- Enforcement of read-only permissions.
- Complete custom role permission configuration.
- Access to other administrative endpoints.
- Revision-specific permissions.
- Department-level content restrictions.
- Email invitation delivery.
- External authentication and role synchronization.

The example permission matrix represents
intended access, not a comprehensive record
of verified permissions.

## 12. Related Documentation

- [Deploy BookStack with Docker](../deployment/deploy-with-docker.md)
- [Troubleshoot Common Issues](../troubleshooting/common-issues.md)
- [Technical Verification Log](https://github.com/MinhPhuong-hub/bookstack-technical-documentation/blob/main/quality/verification-log.md)

## 13. References

- [BookStack Roles and Permissions](https://www.bookstackapp.com/docs/user/roles-and-permissions/)
- [BookStack Administrator Documentation](https://www.bookstackapp.com/docs/admin/)
- [BookStack Release v26.05](https://www.bookstackapp.com/blog/bookstack-release-v26-05/)
