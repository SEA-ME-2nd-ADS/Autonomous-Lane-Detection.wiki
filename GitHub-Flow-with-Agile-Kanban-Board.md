# GitHub Flow with Agile Kanban Board
This guide outlines our team's workflow using GitHub Flow in conjunction with an Agile Kanban board.


## Creating Tasks and Issues
In the "To Do" column, click the "+" button to add a new item.
For each item, create an associated issue by clicking on the item and selecting "Convert to issue".

![image](https://github.com/user-attachments/assets/9f0906fc-5824-401c-aeb1-ddbc7af49917)
![image](https://github.com/user-attachments/assets/decb4af1-c0d8-4bb8-9f54-ecca502320e8)


When creating an issue, use labels to categorize the type of work:

feat: New feature

fix: Bug fix

hotfix: Critical bug fix requiring immediate attention

docs: Documentation changes

refactor: Code refactoring

test: Adding or modifying tests

![image](https://github.com/user-attachments/assets/afbf2fb9-ba25-4fdb-9eb3-cd788951132d)


## Branch Creation from Issues

Navigate to the issue you want to work on.
Click on "Create a branch" on the right side of the issue page.
Name your branch following this convention:

For features: feat/issue-number-short-description

For bug fixes: fix/issue-number-short-description

For hotfixes: hotfix/issue-number-short-description

![image](https://github.com/user-attachments/assets/75815390-ecd3-49a1-9a9e-2080bca08605)
![image](https://github.com/user-attachments/assets/643edabd-f41a-42a9-8d92-a3741a900ab3)


Click "Create branch" and then "Checkout locally" to get the commands for setting up the branch on your local machine.

## Working on Your Branch
Make your changes locally, committing regularly with clear, concise commit messages.
Push your changes to the remote branch.
Move the associated Kanban item to the "In Progress" column.

## Creating a Pull Request
Once your changes are ready for review, go to the repository's main page.
Click on "Pull requests" and then "New pull request".
Select your branch as the compare branch.
Fill in the pull request template with details about your changes.
Link the related issue by typing "Closes #issue-number" in the description.
Assign reviewers and add any relevant labels.

Move the associated Kanban item to the "Review" column.

## Review Process
Reviewers will provide feedback on the pull request.
Make any necessary changes based on the feedback.
Once approved, the pull request can be merged.
Merging and Cleanup
Merge the pull request into the main branch.
Delete the feature branch (this can be done automatically via pull request settings).
Move the associated Kanban item to the "Done" column.


By following this workflow, we ensure a smooth integration of GitHub Flow with our Agile Kanban process, maintaining clear tracking of features and fixes from inception to completion.