
# Create and Organize Content

This guide shows you how to create a structured
knowledge base for your department using BookStack.

You will create a shelf, a book, a chapter, and
a page to organize employee onboarding documentation.

## Prerequisites

Before you begin, make sure you have:

- Access to a BookStack instance.
- Permission to create the required content types.
- Content that you want to organize and publish.

If the required creation actions are unavailable,
contact your system administrator.

## Plan Your Content Structure

Choose content types based on the amount and
purpose of your documentation.

| Content type | Use it to |
| --- | --- |
| Shelf | Group books by department or category. |
| Book | Organize documentation about a specific topic. |
| Chapter | Group related pages within a book. |
| Page | Store individual instructions or information. |

Shelves and chapters are optional. Every page
belongs to a book, either directly or through
a chapter.

For a small collection of documents, a book
with individual pages may be sufficient.

For a larger knowledge base, use shelves and
chapters to group related content.

## Example Scenario

An engineering department wants to organize
onboarding instructions for new employees.

The target structure is:

    Engineering Department (Shelf)
    └── Employee Onboarding (Book)
        └── Environment Setup (Chapter)
            └── Install Git (Page)

## 1. Create a Shelf

1. Select **Shelves** from the top navigation bar.
2. Select **Create New Shelf**.
3. Enter `Engineering Department` in the name field.
4. Enter a description explaining the purpose
   of the shelf.
5. Save the shelf.

The Engineering Department shelf is displayed.
It initially contains no books.

## 2. Create a Book

1. Open the Engineering Department shelf.
2. Select **Create New Book**.
3. Enter `Employee Onboarding` in the name field.
4. Enter a description of the book.
5. Save the book.

BookStack creates the book and associates it
with the Engineering Department shelf.

The new book can exist without chapters or pages.

## 3. Create a Chapter

1. Open the Employee Onboarding book.
2. Select **New Chapter** from the Actions panel.
3. Enter `Environment Setup` in the name field.
4. Enter a description of the chapter.
5. Save the chapter.

The chapter appears in the Book Navigation panel.

You can skip chapter creation when your book
does not require additional content grouping.

## 4. Create a Page

1. Open the Environment Setup chapter.
2. Select **New Page** from the Actions panel.
3. Enter `Install Git` as the page title.
4. Enter the documentation content in the page editor.
5. Save the page.

BookStack displays the published page and a
success notification.

The page also appears under Environment Setup
in the Book Navigation panel.

## 5. Verify the Content Structure

After creating the content, check that:

- The book is associated with the correct shelf.
- The chapter belongs to the correct book.
- The page appears under the correct chapter.
- The published page displays the intended content.

Use the breadcrumbs and Book Navigation panel
to check the content hierarchy.

The expected structure is:

    Engineering Department
    └── Employee Onboarding
        └── Environment Setup
            └── Install Git

## Content Organization Guidelines

When organizing documentation:

- Use descriptive names that reflect user tasks.
- Keep related topics within the same book.
- Create chapters when additional grouping is useful.
- Avoid unnecessary content levels.
- Use consistent terminology across related pages.

A book can belong to multiple shelves. You do
not need to duplicate a book simply to include
it in another category.

## Troubleshooting

### Creation actions are unavailable

Your account may not have permission to create
the selected content type.

Contact your system administrator to confirm
your access permissions.

### I do not know whether to create a chapter

Create a chapter when several related pages
need to be grouped together.

For a small book, you can create pages directly
within the book.

## Next Steps

After creating your content, learn how to edit
pages, manage revision history, and recover
previous versions.

## Additional Resources

- [Content Overview](https://www.bookstackapp.com/docs/user/content-overview/)
- [Organising Content](https://www.bookstackapp.com/docs/user/organising-content/)
- [Roles and Permissions](https://www.bookstackapp.com/docs/user/roles-and-permissions/)
