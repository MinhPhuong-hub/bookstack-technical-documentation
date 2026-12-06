
# Search Content

Use BookStack search to find documentation
without navigating through its entire content
hierarchy.

This guide shows you how to search by page title
and content, interpret search results, and refine
your search when necessary.

## Prerequisites

- Access to a BookStack instance.
- Permission to view the required content.
- A page title or relevant search keyword.

## Choose a Search Method

| Search method | When to use |
| --- | --- |
| Global search | You do not know where the content is located. |
| Book search | You know which book contains the information. |
| Chapter search | You want to search within a specific chapter. |

Global search is available in the top navigation
bar. Book and chapter search fields are available
within their respective views.

## 1. Search by Page Title

1. Select the **Search** field in the top
   navigation bar.
2. Enter the page title or a relevant keyword.
3. Press Enter.
4. Locate the relevant page in the results.
5. Select the page title to open it.

### Example

An engineering employee wants to find instructions
for installing Git.

Enter the following search query:

    Install Git

In the example knowledge base, the results include
the Install Git page within Employee Onboarding.

## 2. Search by Page Content

You can find a page using a keyword contained
within its content, even if you do not know
the page title.

1. Select the global **Search** field.
2. Enter a term related to the information
   you need.
3. Press Enter.
4. Review the matching results.
5. Open the relevant page.

### Example

An employee remembers that an installation
guide contains PowerShell instructions but
does not remember its title.

Enter:

    PowerShell

The search returns the Install Git page because
its content contains the term PowerShell.

## 3. Understand Search Results

Use the information displayed in each result
to determine whether it contains what you need.

| Element | Purpose |
| --- | --- |
| Result count | Indicates the number of matching results. |
| Content title | Identifies the matching item. |
| Parent content | Shows where the item is located. |
| Content excerpt | Provides context for the matching terms. |
| Highlighted terms | Helps identify relevant text within the result. |

For example:

    Install Git
    Employee Onboarding > Environment Setup

This result indicates that the Install Git page
belongs to the Environment Setup chapter within
the Employee Onboarding book.

## 4. Refine Your Search

If a global search returns too many results,
try using a more specific keyword.

The Advanced Search panel provides additional
options for narrowing results.

These include:

- Content type
- Exact matches
- Tags
- User-related options
- Date options

For detailed filter behavior and advanced search
syntax, refer to the official BookStack
Searching Content documentation.

## Troubleshooting

### No relevant results appear

- Check the spelling of your search terms.
- Try a different keyword.
- Check whether search filters are restricting
  the results.
- Confirm that the content exists.
- Ask your administrator to confirm that you
  have permission to view the content.

### Too many results appear

- Use a more specific keyword.
- Search within the relevant book or chapter.
- Consider narrowing results by content type.

### I do not remember the page title

Search for a technical term, command, or phrase
that you remember from the page content.

## Verify the Result

After opening a search result, confirm that:

- The page contains the information you need.
- The page belongs to the expected book
  or chapter, when applicable.

Do not rely solely on the content title when
selecting a result.

## Related Documentation

- [Getting Started with BookStack](../getting-started/getting-started.md)
- [Create and Organize Content](create-and-organize-content.md)

## Additional Resources

- [Searching Content](https://www.bookstackapp.com/docs/user/searching/)
- [Getting Around and Finding Content](https://www.bookstackapp.com/docs/user/getting-around/)
