## Most Severe

### 1. Delayed Data Layer Abstraction Implementation
* Severity - 4
* Likelihood - 4
* Mitigate: implement earlier
* Contingency Plan: prioritize implementing DAL
### 2. Limited Early Testing/Debugging Capabilities
* Severity - 4
* Likelihood - 4 
* Mitigate: test as best as you can with unit tests, robust logging to find errors, use assertions
* Contingency Plan: prioritize debugging, allow for roll backs
### 3. Possible Incompatibility with Modules/Libraries
* Severity - 4
* Likelihood - 3
* Mitigate: research how to set up and use libraries/modules, test that libraries/modules work together
* Contingency Plan: have someone who set up libraries/modules available to help or fix problems
### 4. Manual Integration Test Plan
* Severity - 4
* Likelihood - 3
* Mitigate: research automatic testing, test different automatic testing tools
* Contingency Plan: well document the manual testing, clean test code, create proper test cases with manual testing
### 5. Security Risk with Logger
* Severity - 4
* Likelihood - 3
* Mitigate: ensure restrictions are put in place, test with non important info first to see if logging info is lost
* Contingency Plan: send logger info to a back up file/server
### 6. IndexedDB Data Getting Jumbled
* Severity - 5
* Likelihood - 2
* Mitigate: be cautious that data in a row is not mismatched across columns
* Contingency Plan: do some refactoring to fix mismatching
### 7. Lag with Datasets
* Severity - 4
* Likelihood - 2
* Mitigate: use small datasets, test early with dataset to observe need of optimizations
* Contingency Plan: create a server using node.js or other server language to offload
### 8. Managing Security/Permissions for Pipelines to Avoid Downtime
* Severity - 4
* Likelihood - 2
* Mitigate: staggered pipeline deployment, regularly update and maintain pipeline, multiple reviews before Git commit to branch
* Contingency Plan: update security/permissions as needed during downtime
### 9. Code Changes Close to Deadline
* Severity - 4
* Likelihood - 2
* Mitigate: put in strict deadlines
* Contingency Plan: shadow dev team to prepare for what tests may be needed
### 10. Inconsistency with gherkins style (ESLint does not check Gherkin files)
* Severity - 2
* Likelihood - 3
* Mitigate: follow a style guide for creating gherkins in wiki
* Contingency Plan: refactor gherkin files

## Least Severe