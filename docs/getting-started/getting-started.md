
# Getting Started with BookStack

BookStack is a knowledge management platform
that helps you organize, access, and maintain
documentation in one place.

This guide introduces the BookStack workspace
and walks you through finding and reading your
first page.

## Before You Begin

Make sure you have:

- The URL of your organization's BookStack instance.
- An active account with permission to view content.
- A web browser.

Contact your system administrator if you do not
have access to BookStack.

## Understand the Content Structure

BookStack organizes documentation using four
content types.

| Content type | Purpose | Example |
| --- | --- | --- |
| Shelf | Groups related books. | Engineering Department |
| Book | Organizes documentation around a topic. | Employee Onboarding |
| Chapter | Groups related pages within a book. | Environment Setup |
| Page | Contains the actual documentation. | Install Git |

A book can contain pages directly or organize
them into chapters.

Shelves and chapters are optional. A page must
belong to a book, either directly or through
a chapter.

A book can appear on multiple shelves.

### Example Structure

    Engineering Department (Shelf)
    └── Employee Onboarding (Book)
        └── Environment Setup (Chapter)
            └── Install Git (Page)

In this example, a new engineering employee
can find installation instructions within the
employee onboarding documentation.

## 1. Access BookStack

1. Open your organization's BookStack URL.
2. Sign in using your organization's configured
   authentication method.
3. Select **Books** from the top navigation bar.

The Books screen displays the books available
to your account.

## 2. Navigate to a Page

For this example, assume that your organization
has already created the employee onboarding
documentation shown above.

1. Select **Shelves** from the top navigation bar.
2. Open **Engineering Department**.
3. Open **Employee Onboarding**.
4. Open **Environment Setup**.
5. Select **Install Git**.

The page displays its title and documentation content.

Your organization may use different names and
content structures.

### Navigate Between Content

Use the following navigation elements to move
between related content:

| Navigation element | Purpose |
| --- | --- |
| Top navigation | Access books, shelves, and global search. |
| Breadcrumbs | Return to parent content. |
| Book Navigation | Browse chapters and pages within the current book. |

## 3. Find Content Using Search

If you do not know where a page is located,
use the global search bar.

1. Select **Search** in the top navigation bar.
2. Enter a page title or a relevant keyword.
3. Press Enter.
4. Select the relevant result.

For example, searching for `Install Git` can
help you locate the installation guide.

You can also search for a term contained within
a page, such as `PowerShell`.

## Verify Your Progress

You have successfully completed this guide
when you can:

- Access BookStack.
- Distinguish shelves, books, chapters, and pages.
- Navigate to a page.
- Find content using a search query.

## Troubleshooting

### I cannot sign in

Contact your system administrator to confirm
your account status and authentication method.

### I cannot find a book or page

- Check the spelling of your search query.
- Try a different keyword.
- Ask the content owner or system administrator
  to confirm that you have viewing permission.

### I cannot see content creation or editing actions

Your account may not have the required permissions.

Contact your system administrator if you need
additional access.

## Next Steps

Once you are familiar with the BookStack workspace,
you can learn how to:

- Create and organize content.
- Edit pages and manage revisions.
- Search and retrieve information.

## Additional Resources

- [BookStack Content Overview](https://www.bookstackapp.com/docs/user/content-overview/)
- [Getting Around and Finding Content](https://www.bookstackapp.com/docs/user/getting-around/)
- [Official User Documentation](https://www.bookstackapp.com/docs/user/)
