## Summary
While creating a new blank project in GitLab, the UI displays an incorrect label.  
The button text reads **"Create black project"** instead of the expected **"Create blank project"**.  
This typo may confuse users and reduce clarity in the project creation workflow.

## Steps to reproduce
1. Open the GitLab application.
2. Navigate to: https://gitlab.com/projects/new#blank_project
3. Scroll to the **Blank project** section.
4. Observe the text on the project creation button or header.

## What is the current bug behavior?
The user sees the incorrect label **"Create black project"**, which is a spelling mistake and not logically related to project creation.

## What is the expected correct behavior?
The label should correctly display **"Create blank project"**, referring to the process of creating a project without templates.

## Relevant logs and/or screenshots

(Insert screenshot here)
     
## Relevant logs and/or screenshots

```![Bug screenshot](Bug_Screenshot_Project.png)```

## Possible fixes
- Correct the UI string in the project creation view.
- Likely source: the template text field for button label or translation file.  
  For example, update the string:
"Create black project" → "Create blank project"


## Whom do you report / Assign To / Tags
/label ~bug ~reproduced ~needs-investigation  
/cc @project-manager  
/assign @qa-tester

## Priority
**Minor** — Typographical issue that does not block functionality but should be corrected for usability and professionalism.

