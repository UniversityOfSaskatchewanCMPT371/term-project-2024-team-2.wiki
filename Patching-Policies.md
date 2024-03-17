## Overview
Sometimes, things go awry after we have cut a release. This is where patching comes in! This document will go over the concepts of semantic versioning and how patches are to be done.

## Semantic Versioning
Semantic Versioning is the standard three-number (X.Y.Z) versioning for software. They represent the major, minor, and patch versions of software.

![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/60230689/ab614e1c-a031-402d-af90-a95e51f53ff9)

For our perspectives in the class project, each iterable deliverable represents a major version. I.e. the tag release for `ID2` is synonymous with version `2.0.0`. If patching is required, we will need to increment the patch version of the ID. This will be addressed in the next section. More information on Semantic Versioning can be found [here](https://medium.com/@TippuFisalSheriff/a-guide-for-android-app-releases-semantic-versioning-2-0-0-cb18526280c9).

## Patching Procedures
When we need to patch after releasing a version, we DO NOT follow the standard GitFlow of our [Branching Strategy](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/wiki/Branching-Strategy), as we are on a time crunch. Instead, we follow this procedure:
1. Create a GitHub issue for the fix
2. Checkout `master` locally (or the version if `master` has diverged)
3. Create a branch for the issue
4. Make the fix
5. Test the fix
6. Create a PR for the fix targeting `master` and add any details on the issue as you normally would for a PR
7. Get your Reviews and test your fix on the preview URL that is automatically generated on the PR
8. Merge the PR
9. Once the PR is merged, create a new tag in the form `IDX.0.P`, where `X` is the ID number and `P` is the newly incremented patch number. So for example, if we had released `ID2` our new version would be `ID2.0.1`, or if we had many patches we would move from a tag like `ID2.0.15` to `ID2.0.16`.
10. We will then need to re-submit the assignment with the new version.
