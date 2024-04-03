## Most Severe

### 1. Lots of class deadlines at end of term
* Severity - 4
* Likelihood - 4
* Mitigate: start working on tasks early
* Contingency Plan: have a back up person ready to take on more tasks
### 2. Incomplete smoke test coverage
* Severity - 4
* Likelihood - 4 
* Mitigate: implement extensive smoke tests
* Contingency Plan: take note of what cannot be tested, ensure it is covered with unit tests
### 3. Not enough time to fix bugs in bug party
* Severity - 4
* Likelihood - 4
* Mitigate: conduct extensive unit testing
* Contingency Plan: document the bugs found, resolve the most priority bugs in the limited time
### 4. Lag with datasets
* Severity - 4
* Likelihood - 4
* Mitigate: use small datasets, test early with dataset to observe need of optimizations
* Contingency Plan: create a server using node.js or other server language to offload
### 5. Not updating local branch with release branch changes frequently
* Severity - 4
* Likelihood - 3
* Mitigate: - create an alert to update your branch with the release branch
* Contingency Plan: revert merge, check old commit histories in the PR
### 6. Incomplete happy path testing
* Severity - 4
* Likelihood - 3
* Mitigate: write smoke tests for each feature/component
* Contingency Plan: prioritize smoke test creation
### 7. Limited early + testing debugging capabilities
* Severity - 3
* Likelihood - 4
* Mitigate: test as best as you can with unit tests, robust logging to find errors, use assertions
* Contingency Plan: prioritize debugging, allow for roll backs
### 8. Security risks for logger to leak info
* Severity - 5
* Likelihood - 2
* Mitigate: ensure restrictions are put in place, only send to "this spot”, test with non important info first to see if logging info is lost
* Contingency Plan: send logger info to a back up location
### 9. Manual integration test plan
* Severity - 4
* Likelihood - 2
* Mitigate: research automatic testing, test different automatic testing tools
* Contingency Plan: well document the manual testing, clean test code, create proper test cases with manual testing
### 10. Code changes close to deadline
* Severity - 3
* Likelihood - 2
* Mitigate: put in strict deadlines
* Contingency Plan: shadow dev team to prepare for what tests may be needed

## Least Severe