## Most Severe

### 1. Midterms
* Severity - 4
* Likelihood - 5
* Mitigate: know everyones schedule, plan around midterms
* Contingency Plan: have someone ready to take over or help complete task
### 2. Possible Incompatibility with Modules/Libraries
* Severity - 4
* Likelihood - 5
* Mitigate: research how to set up and use libraries/modules, test that libraries/modules work together
* Contingency Plan: have someone who set up libraries/modules available to help or fix problems
### 3. Limited Early Testing/Debugging Capabilities
* Severity - 3
* Likelihood - 4 
* Mitigate: test as best as you can with unit tests, robust logging to find errors, use assertions
* Contingency Plan: prioritize debugging, allow for roll backs
### 4. IndexedDB May Overflow Browser Memory
* Severity - 4
* Likelihood - 3
* Mitigate: research and test indexedDB if it can be used
* Contingency Plan: pivot to a server, drop columns from data point instantiation before querying indexedDB
### 5. Lag with Datasets
* Severity - 4
* Likelihood - 3
* Mitigate: use small datasets, test early with dataset to observe need of optimizations
* Contingency Plan: create a server using node.js or other server language to offload
### 6. Manual Integration Test Plan
* Severity - 4
* Likelihood - 3
* Mitigate: research automatic testing, test different automatic testing tools
* Contingency Plan: well document the manual testing, clean test code, create proper test cases with manual testing
### 7. Inconsistency with gherkins style (ESLint does not check Gherkin files)
* Severity - 2
* Likelihood - 4
* Mitigate: follow a style guide for creating gherkins in wiki
* Contingency Plan: refactor gherkin files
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
### 10. Inadequate Documentation
* Severity - 3
* Likelihood - 2
* Mitigate: review code (methods and classes) before pushing to codebase, follow strict documentation rules
* Contingency Plan: refactor for self explanatory code

## Least Severe