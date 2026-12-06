
# Documentation Style Guide

## 1. Purpose

This style guide defines the writing, formatting,
terminology, and quality standards for the
BookStack Technical Documentation project.

Its objectives are to:

- Maintain technical accuracy.
- Improve readability and usability.
- Ensure consistency across documents.
- Support English–Vietnamese translation.
- Simplify documentation review and maintenance.

These standards apply to all documentation
created and maintained within this project.

## 2. Writing Principles

Documentation should be:

- Accurate.
- Clear.
- Concise.
- Complete.
- Consistent.
- Task-oriented.
- Easy to navigate.

Prioritize the reader's goal over unnecessary
technical detail.

## 3. Voice and Tone

Use a professional, direct, neutral, and
helpful tone.

### Use Active Voice

Preferred:

    Select Settings to configure BookStack.

Avoid:

    Settings should be selected to configure
    BookStack.

### Address the Reader Directly

Preferred:

    You can restore an earlier revision.

Avoid:

    The user is able to restore an earlier
    revision.

### Use Imperative Verbs in Instructions

Preferred:

    Open the book.
    Select Edit.
    Save the page.

Avoid:

    You will need to go ahead and open the book.

### Avoid Unnecessary Adjectives

Preferred:

    Docker Compose starts the services.

Avoid:

    Docker Compose easily and quickly starts
    the services.

Avoid describing tasks as simple, obvious,
or easy, since difficulty depends on the
reader's experience.

## 4. Language Standards

Use American English as the primary
documentation language.

### Sentence Structure

- Prefer short, direct sentences.
- Express one main idea per sentence.
- Use familiar words where possible.
- Avoid unnecessary repetition.
- Define unfamiliar technical concepts.

### Abbreviations

Introduce unfamiliar abbreviations on first use.

Example:

    Role-based access control (RBAC)

Common abbreviations may remain undefined
when appropriate for the target audience.

### Capitalization

Use sentence case for headings.

Preferred:

    Configure department access permissions

Avoid:

    CONFIGURE DEPARTMENT ACCESS PERMISSIONS

Preserve capitalization in official product
names and exact interface labels.

## 5. Terminology

Use the preferred terminology defined in the
[English–Vietnamese Terminology Glossary](bilingual-glossary.md).

Use one consistent term for each concept.

| Preferred | Avoid |
| --- | --- |
| Page | Article, document page, entry |
| Revision | Page version, edit version |
| Role | User group, permission group |
| Permission | Access privilege, authorization rule |
| Container image | Docker file, container template |
| Restore | Recover back, revert back |

Alternative terms may be used when they
represent a different technical concept.

Distinguish authentication from authorization,
product versions from page revisions, and
backup from recovery.

## 6. Document Structure

Choose the content structure according to
the reader's goal.

### Getting Started Guide

Recommended structure:

1. Introduction.
2. Prerequisites.
3. Essential concepts.
4. First meaningful task.
5. Expected results.
6. Next steps.

### How-to Guide

Recommended structure:

1. Task-oriented title.
2. Purpose.
3. Prerequisites.
4. Sequential instructions.
5. Expected results.
6. Troubleshooting.
7. Related documentation.

### Administration Manual

Recommended structure:

1. Purpose and scope.
2. Technical prerequisites.
3. Configuration requirements.
4. Procedures.
5. Verification.
6. Security considerations.
7. Limitations.

### Deployment Guide

Recommended structure:

1. Environment requirements.
2. Architecture.
3. Configuration.
4. Deployment procedures.
5. Verification.
6. Troubleshooting.
7. Maintenance considerations.

### Troubleshooting Guide

Recommended structure:

1. Symptoms.
2. Diagnosis.
3. Cause.
4. Resolution.
5. Verification.
6. Prevention.

### Release Notes

Recommended structure:

1. Release information.
2. Overview.
3. Product changes.
4. User impact.
5. Required or recommended actions.
6. Upgrade considerations.
7. Verification guidance.

### Reference Documentation

Use structured information intended for lookup.

Examples include:

- Terminology glossaries.
- Configuration references.
- Command references.
- Permission matrices.

## 7. Headings and Navigation

- Use one H1 heading per document.
- Use H2 headings for major sections.
- Use H3 headings for subsections.
- Do not skip heading levels.
- Use descriptive, task-oriented headings.
- Avoid unnecessary heading depth.

Preferred:

    Restore an older revision

Avoid:

    Other information

Use meaningful link text.

Preferred:

    See the backup and recovery guide.

Avoid:

    Click here for more information.

Use relative links between documents in
the same repository whenever possible.

## 8. Procedures

Write procedures as numbered lists.

- Begin each step with an action verb.
- Present actions in execution order.
- Keep individual steps focused.
- Include required prerequisites.
- Identify the expected result.
- Explain how to verify success.

Example:

    1. Open the page you want to modify.
    2. Select Edit.
    3. Update the page content.
    4. Save the page.

    BookStack displays the updated content
    and records a new revision.

Do not combine unrelated actions into
a single step.

Use conditional instructions when the
interface or behavior may vary.

Do not invent interface labels that have
not been verified.

## 9. User Interface Labels

Use bold formatting for interface elements,
including:

- Buttons.
- Menus.
- Navigation items.
- Tabs.
- Fields.
- Selectable options.

Preserve the exact capitalization and
spelling displayed by the application.

Examples:

    Select **Edit**.

    Open **Settings** > **Users**.

    Select **Restore**.

Use "select" for general interface actions
unless another verb is more appropriate.

Do not translate interface labels when
documenting the English-language interface.

## 10. Commands and Code

Use inline code formatting for:

- Commands mentioned within sentences.
- File names.
- File paths.
- Environment variables.
- Configuration keys.
- Technical identifiers.

Examples:

    `compose.yaml`
    `APP_KEY`
    `docker compose ps`

Use fenced code blocks for executable
commands and configuration examples.

Specify the appropriate language:

- powershell
- bash
- yaml
- json
- text

Do not include terminal prompts in commands
that readers are expected to copy.

Preferred:

    docker compose ps

Avoid:

    PS C:\Users\Admin> docker compose ps

Separate executable commands from expected
output.

Preserve indentation, quotation marks,
capitalization, and special characters.

Do not include actual passwords, tokens,
application keys, or other secrets.

## 11. Notes, Warnings, and Cautions

Use notes for supplementary information.

Example:

> NOTE: Available actions depend on your
> assigned permissions.

Use warnings for actions that may result
in significant data loss or operational
disruption.

Example:

> WARNING: Adding the `-v` option to
> `docker compose down` can remove persistent
> volumes and destroy stored data.

Place warnings before the potentially
destructive action.

Explain:

- The action that introduces the risk.
- The possible consequence.
- How to avoid or reduce the risk.

Do not rely on color alone to communicate
important safety information.

## 12. Tables and Lists

Use tables when readers need to compare
or look up structured information.

Use numbered lists for sequential procedures.

Use unordered lists for:

- Prerequisites.
- Recommendations.
- Non-sequential requirements.
- Feature summaries.

Avoid excessively wide tables or long
paragraphs inside table cells.

## 13. Screenshots and Visual Content

Include screenshots when they improve
understanding or help readers locate an
interface element.

Screenshots should:

- Represent the relevant product version.
- Focus on the required interface area.
- Contain readable text.
- Avoid unnecessary visual distractions.
- Exclude passwords and sensitive information.
- Use descriptive file names.
- Include meaningful alternative text.

Recommended file names:

    revision-history.png
    revision-comparison.png
    user-role-assignment.png

Use diagrams to explain relationships,
architecture, or system behavior.

Do not replace essential procedural
instructions with screenshots alone.

## 14. English–Vietnamese Translation

Follow the project terminology glossary.

Translations must preserve:

- Technical meaning.
- Procedural order.
- Configuration values.
- Warnings and limitations.
- Verification status.
- Expected results.

Do not translate:

- Product names.
- Commands.
- Code identifiers.
- Environment variables.
- File paths.
- Exact English interface labels.

Maintain cross-language links between
corresponding documents.

When updating a source document, review
its translated versions for necessary changes.

## 15. Technical Accuracy and Evidence

Distinguish between the following evidence
categories:

| Category | Meaning |
| --- | --- |
| Verified | Confirmed through hands-on execution and observed results. |
| Source-based | Supported by authoritative product documentation. |
| Tester-confirmed | Reported by the person performing the test. |
| Proposed | Recommended but not yet executed. |
| Not tested | No execution evidence is available. |
| Partially verified | Only part of the expected behavior was confirmed. |

Do not present proposed procedures as
completed tests.

Do not mark an operation as successful
solely because its interface action exists.

Record the tested product version and
environment where relevant.

Clearly identify known limitations.

## 16. Source Management

Prefer authoritative technical sources:

1. Official product documentation.
2. Official release announcements.
3. Official source repositories.
4. Container image maintainer documentation.
5. Direct product verification.

Use community sources as supplementary
information when appropriate.

Distinguish official product information
from independent project recommendations.

Include relevant source links.

## 17. Version Control

Maintain documentation in Git.

Use descriptive commit messages.

Examples:

    docs: add page revision management guide

    docs: clarify application key requirements

    docs: update deployment verification results

Keep commits focused on related changes.

Review affected documents when modifying
shared procedures or terminology.

Use pull requests for substantial changes
when a review process is available.

Do not record independent reviewer approval
unless an actual reviewer has participated.

## 18. Documentation Review Checklist

### Technical Review

- [ ] Technical claims have supporting evidence.
- [ ] Product versions are identified where relevant.
- [ ] Prerequisites are accurate.
- [ ] Instructions are technically correct.
- [ ] Commands and configuration examples are valid.
- [ ] Expected results are documented.
- [ ] Permissions and limitations are identified.
- [ ] Destructive actions include warnings.
- [ ] Untested behavior is identified.

### Editorial Review

- [ ] The document has a clear reader goal.
- [ ] Headings are descriptive and consistent.
- [ ] Language is clear and concise.
- [ ] Terminology follows the glossary.
- [ ] Instructions use active voice.
- [ ] UI labels are formatted consistently.
- [ ] Markdown formatting is correct.
- [ ] Links are valid.
- [ ] Screenshots support the relevant task.

### Bilingual Review

- [ ] Technical meaning is preserved.
- [ ] Commands and configuration values are unchanged.
- [ ] Terminology is consistent.
- [ ] Warnings are preserved.
- [ ] Verification limitations are preserved.
- [ ] Corresponding language versions are linked.
- [ ] Changes are synchronized across translations.

### Publication Review

- [ ] Navigation includes the document.
- [ ] Internal links resolve correctly.
- [ ] Code blocks render correctly.
- [ ] Images display correctly.
- [ ] Sensitive information is excluded.
- [ ] Documentation limitations are disclosed.
- [ ] The documentation build succeeds.

## 19. Quality Framework

Evaluate documentation against the following
nine quality characteristics.

| Quality category | Characteristics |
| --- | --- |
| Easy to use | Task orientation, accuracy, completeness |
| Easy to understand | Clarity, concreteness, style |
| Easy to find | Organization, retrievability, visual effectiveness |

This framework supports consistent technical
and editorial evaluation.

## 20. Maintenance

Review this style guide when:

- Documentation requirements change.
- Product terminology changes.
- New content types are introduced.
- Translation inconsistencies are identified.
- Reader feedback reveals recurring problems.
- Documentation tooling changes.

Record substantial changes in Git.

## 21. Methodological References

- Docs for Developers: An Engineer's Field Guide
  to Technical Writing, Second Edition.
- Developing Quality Technical Information:
  A Handbook for Writers and Editors, Second Edition.

The project-specific conventions in this guide
are informed by these references and the needs
of the independent documentation project.
