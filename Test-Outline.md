# Original Assumption's

Originally we planned on using Playwright with gherkins, to automate our testing, with Jest for unit level testing. This had to be dropped after our spike as we could not get playwright to emulate a virtual reality environment. This switched us to realy heavily on our Gherkins with a large amount of automated testing with Jest for unit tests to properly verify the accuracy of the application.

# Use of Gherkins

Gherkins are a powerful tool that allow us to have a standardized way of writing, and reviwing test cases. They would normally be followed by a set of step definitions to run with the playwright, which has been removed due to playwright not running WebXR (See how to write a gherkin, for more on gherkins). By using the gherkins, we can formally create and recreate the tests with a high level of accuracy, and also add different test cases such as files for the tester to use with the application.

We will write the gherkins as early as we can, large parts of their functionality comes from BDD, and the final Manual test will be performed based on the gherkins.

# Unit Tests

All unit tests will be written by the developer creating the feature and must be completed before the QA team is to take over and very the other parts of the functionality.

# Smoke Test

When the test team is performing a smoke test after the the feature is complete, they will talk to the developer who implemented the feature to fix any bugs that are found. Once all unit tests are passed, and issues have been resolved the feature will be complete its smoke test.

# Post Code Freeze

After the code freeze is complete, the test team will compile all of the gherkins, run the manual tests and then update the test matrix based on the results of the testing performed.

