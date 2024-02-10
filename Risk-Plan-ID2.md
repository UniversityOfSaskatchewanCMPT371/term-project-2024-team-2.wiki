## Most Severe

### 1. CSPIP Interviews
* Severity - 4
* Likelihood - 5
* Mitigate: know everyones schedule, plan around midterms
* Contingency Plan: have someone ready to take over or help complete task
### 2. Code Changes Close to Deadline
* Severity - 4
* Likelihood - 3
* Mitigate: put in strict deadlines
* Contingency Plan: shadow dev team to prepare for what tests may be needed
### 3. Possible Incompatibility with Modules/Libraries
* Severity - 3
* Likelihood - 4
* Mitigate: research how to set up and use libraries/modules, test that libraries/modules work together
* Contingency Plan: have someone who set up libraries/modules available to help or fix problems
### 4. Manual Integration Test Plan
* Severity - 4
* Likelihood - 3
* Mitigate: research automatic testing, test different automatic testing tools
* Contingency Plan: well document the manual testing, clean test code, create proper test cases with manual testing
### 5. IndexedDB May Overflow Browser Memory
* Severity - 4
* Likelihood - 3
* Mitigate: research and test indexedDB if it can be used
* Contingency Plan: pivot to a server, drop columns from data point instantiation before querying indexedDB
### 6. Lag with Datasets
* Severity - 4
* Likelihood - 3
* Mitigate: use small datasets, test early with dataset to observe need of optimizations
* Contingency Plan: create a server using node.js or other server language to offload
### 7. Learning New Tech Stack
* Severity - 4
* Likelihood - 3
* Mitigate: open communication between dev and test team to share what they know and help each other out, share where to learn this new tech stack
* Contingency Plan: prepared to help each other, walk group member through their problem, take on another task
### 8. Managing Security/Permissions for Pipelines to Avoid Downtime
* Severity - 5
* Likelihood - 2
* Mitigate: staggered pipeline deployment, regularly update and maintain pipeline, multiple reviews before Git commit to branch
* Contingency Plan: update security/permissions as needed during downtime
### 9. Limited Early Testing/Debugging Capabilities
* Severity - 2
* Likelihood -4 
* Mitigate: test as best as you can with unit tests, robust logging to find errors, use assertions
* Contingency Plan: prioritize debugging, allow for roll backs
### 10. Unoptimized Code
* Severity - 3
* Likelihood - 2
* Mitigate: testing to find the unoptimized code
* Contingency Plan: prioritize refactoring code

## Least Severe