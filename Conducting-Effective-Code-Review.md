# Purpose of a Pull Request
A pull request (PR) is the culmination of your work on a feature or issue. It can feel tedious writing out everything that you did and why, but it is critical because no one else who is reading the PR knows the trials and tribulations you went through to get to your final product. So take a bit of credit and write about what you did.

Pull requests also offer a point of validation to keep team members up to date and allow us to ensure that our checks and balances are accounted for before the work progresses into a release.

***

# Creating a Pull Request
When creating a PR, there are 4 critical things to include:
- The issue numbers related to the code change
- What you did
- Why you did it
- How you tested it

## Issue Numbers
Associating issue numbers with a PR allows us to follow through the full cycle from problem to solution. Generally speaking, we should avoid code changes whenever possible. That is because whenever we introduce code changes we introduce more risk to the project, so we better have a really good reason for doing so. By referencing the issue that prompted the code changes, reviewers have the context to evaluate whether the proposed changes accomplish the goal and accomplish the goal effectively. 

There are two places where issues should be referenced:
1. In the `Development` section of the tab on the right-hand side of a PR

![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/60230689/814b648a-d0cd-4439-ba25-fc8e5d8683f6)

2. In the main description of the issue

"Closes #<issue_number>"

In this way, the issue will automatically close when the PR is merged and we can trace the logic of the code changes.

## What you did and Why
You implicitly know the rationale of your changes and the fruits of your labour. No one else does. The PR is your chance to go through your thought process. A good description of your changes generally follows the pattern of:
- The problem was A
- I tried X, Y, and Z
- Only X and Z worked
- I chose Z because....

In this way, it shows diligent reasoning in your development choices. Additionally, it makes review easier because we don't need to waste time asking "Why is this like this?" "Why was this approach chosen?" "Why are we adding a new package dependency?" By explaining your conclusions and how you got there, you allow your reviewers to get into your headspace and understand what you did and why.

## How it was Tested
### Unit Testing
All PRs should have unit tests. If we are introducing new behaviour we must ensure that at least the base unit of this behaviour functions appropriately. The unit tests should be self-explanatory when reading them (or you know, in doc strings if the logic is more obtuse) but it is good practice to provide a brief list on the important ones introduced, or existing tests that were changed.

### Integration Testing
We do have a QA team that tests for each release, but developers must ensure that the small slice of what they made works. In this section, you describe the manual testing that you did and how you know that it worked. For example, if you refactored old code that wrote to a file to make it more efficient, you could say "I ran the old code and new code on the same dataset. I took a `diff` of the two files and the contents were identical. I also timed each execution and the new code is twice as fast and has 80% on the memory footprint. Here is a summary of my timings." Alternatively, if you made a UI change, you could include before and after screenshots or screen recordings to tangibly demonstrate what the difference is.

Listing the steps that you took to make sure your feature works also helps the QA in creating effective integration tests to make sure your feature works in the context of the whole application

Additionally, simply running unit tests is not sufficient. It is very possible for unit tests to run and pass without the application being able to start.

***

# Reviewing a Pull Request
When reviewing a pull request, it is good practice to read the PR summary and its associated issue to make sure you understand what is being solved and the proposed solution. It's important to get into the other developer's headspace and familiarize yourself with the problem before analyzing what they have done.

When adding comments and asking questions, we must always be constructive and curious; not critical and close-minded. Reviews and suggestions are about the team reaching the best solution together, not the judgment of one developer's isolated contributions. Discussions around the pros and cons of different solutions should be welcomed and offered in good faith. Furthermore, when suggestions are made on your PR, it shouldn't be taken as a personal attack or criticism of your work, but as a suggestion on how improvements can be made.

***

# Final Words on Pull Requests
Finally, it is important to keep PRs as small as possible. This also goes into issue scoping but is important to remember in the moments when you get the thought "Well I'm here, I might as well change this at the same time." There is an expression that goes:

> If a reviewer is presented with a 10-line pull request, they will find 10 issues;
>
> If a reviewer is presented with a 400-line pull request, they will approve it no problem, all looks swell.

The readability of PRs is very important and their size should be kept to a minimum.
