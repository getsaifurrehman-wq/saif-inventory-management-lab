SAIF-005 Inventory Management Assignment

1. Project Introduction

In this assignment, we worked with Git and GitHub. The project name is TSO Inventory. The main purpose was to learn Git branches, commits, pull requests, and merge conflicts through practical work.

2. Repository Details

Repository Name: saif-inventory-management-lab

We created four branches:

  main
  training/integration
  feature/quantity-management
  feature/location-tracking

Both feature branches were created from the same integration branch.

3. Developer A – Quantity Management

Developer A worked on Quantity Management.

The following changes were made:

 Added Quantity as a required field.
  Changed the low-stock threshold from 5 to 10.
  Updated the README file.
  Updated the requirements file.
  Created commits and pushed the changes to GitHub.
  Created a Pull Request.

PR Link: https://github.com/getsaifurrehman-wq/saif-inventory-management-lab/pull/2

Developer A’s Pull Request was successfully merged.

4. Developer B – Location Tracking

Developer B worked on Location Tracking.

The following changes were made:

 Added Location as a required field.
  Enabled inventory tracking.
  Updated the README file.
  Updated the requirements file.
  Created commits and pushed the changes.
  Created a separate Pull Request.

PR Link: https://github.com/getsaifurrehman-wq/saif-inventory-management-lab/pull

Developer B’s Pull Request is still open and ready for review.

5. Merge Conflict

A merge conflict occurred when we tried to combine the changes of both developers.

Conflicts occurred in these three files:

 README.md
  config/inventory.json
  docs/requirements.md

The reason was that both developers modified the same files with different changes.

6. Conflict Resolution

We manually resolved the conflicts by combining the changes of both developers.

The final system includes:

  ID as a required field.
  Name as a required field.
  Quantity as a required field.
  Location as a required field.
  Low-stock threshold set to 10.
  Inventory tracking enabled.

We removed the conflict markers, committed the changes, and pushed them to GitHub.

A screenshot of the merge conflict was saved in the evidence folder.

7. Final Testing

We checked the following things:

  All required fields are present.
  Low-stock threshold is 10.
  Inventory tracking is enabled.
  JSON configuration was checked manually.
  Conflict markers were checked.
  Developer A’s PR was merged.
  Developer B’s PR is still open.
  Evidence files were added to the repository.

8. Git Commands and Their Purposes

1. git clone – To download the repository.
2. git branch – To check branches.
3. git switch – To change branches.
4. git add – To stage changes.
5. git commit – To save changes.
6. git push – To upload changes to GitHub.
7. git fetch – To get remote updates.
8. git merge – To combine branches.
9. git status – To check the working tree.
10. git log – To view commit history.
11. git diff – To compare changes.

9. Technical Questions and Answers

Q1. What is Git?

Git is a version control system used to track changes in project files.

Q2. What is GitHub?

GitHub is an online platform where developers store projects and work together.

Q3. What is a branch?

A branch is a separate line of development where a developer can work independently.

Q4. What is a commit?

A commit is a saved record of changes in a project.

Q5. What is a Pull Request?

A Pull Request is a request to review and merge changes from one branch into another.

Q6. What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine different changes made to the same part of a file.

Q7. How do we resolve a Merge Conflict?

We check both versions, combine the required changes, remove conflict markers, and then commit and push the resolved files.

Q8. What is the difference between Git Fetch and Git Pull?

Git Fetch downloads remote updates without merging them. Git Pull downloads and integrates the updates into the current branch.

10. What I Learned

Through this assignment, I gained practical experience with Git and GitHub. I learned how to create branches, make commits, create Pull Requests, and resolve merge conflicts.

11. AI Assistance

AI was used for basic guidance and troubleshooting.