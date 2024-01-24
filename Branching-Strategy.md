# Branching Strategy

The branching strategy that we will be using is more or less a simplified version of the GitFlow strategy.
![](http://releaseflow.org/img/releaseflow-main.png)

## 1. Main Branch
* Exclusively contain fully completed and tested deliverables.
* Deployed to the Production environment.
## 2. Release Branch
* Contain completed and tested work of the current deliverable, once the deliverable is finished, will be merged into the main branch through a Pull Request (attached with a Git issue).
* Serve as the starting point for all pull requests and topic branches.
* Code freeze occurs on the Friday before the deliverable deadline; no new merges are accepted on the release branch thereafter.
* Get deployed to Testing Environment.
* Release branch naming convention:

```
release/<deliverableNumber>

```
## 3. Individual/Topic Branches
* Contain work-in-progress features and bug fixes.
* Based off the current release branch.
* Upon completion, should be merged into the release branch
* Topic branch naming convention:

```
<#issueNumber>-name-of-the-branch

```

* Commit message convention:


```
<#issueNumber> [Action] Short summary (50 chars or less, this is the subject)

More detailed explanatory text, if necessary. Maximum 80 characters to wrap it.

- Hyphen for bullet points.

```
* Good Examples of Commit Messages:
```
feat: improve performance with lazy load implementation for images
chore: update npm dependency to latest version
Fix bug preventing users from submitting the subscribe form
Update incorrect client phone number within footer body per client request
```
* Bad Examples of Commit Messages:
```
fixed bug on landing page
Changed style
address review comment
oops
I think I fixed it this time?
[empty commit messages]
```
## 4. How to deal with bugs
* If bugs are found mid-release, bug fixes should be merged in the release branch.
* If bugs are found in the after a release branch is merged:

-> Merge the bug fix into the release branch.

-> Re-merge the release branch into the main branch.

## 5. Development environments
* Testing Environment
* Production Environment

## 6.  GitHub actions/ Build Pipeline

The flow should be as follows:
1. Run default actions (e.g. build the application, run check style, security scanning, tests, etc).
2. If PR is into release, deploy to Testing environment (run vite development server).
3. If the sprint is completed and ready, merge it into the production environment. (run build & then get Firebase to deploy)
