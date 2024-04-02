# Artifact Inspection: Tony Nguyen
- GitHub Inspection Issue: [#86](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/86)
- GitHub Work Issue: [#73](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/73)
- Date of Inspection: Monday, February 5th, 2024
- Incremental Deliverable: 2

## Participants:
- Author: Tony Nguyen
- Reader: Jesse Haug
- Moderator/Recorder: Matthew Buglass
- Inspector: Quinn Brown

## Review Package:
Artifact to be inspected: [Logging Config](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/85)

### Work Overview:

### Challenges Addressed/Encountered:
- Tests written with Jest don't work with the Vite project, need to install Babel to resolve this. Now imported modules can be run and tested.
- Log4js (logging package) is asynchronous by default. I employed log4js.shutdown() to sync code execution in test cases. I did not know this and wasted a handful of time questioning my sanity.

## Meeting Minutes:
### Reading:
Babel RC file
- Unsure of what it does
- Config file specifying default values to allow log4js to be Vite and Typescript-compatible
Log config:
- appenders define the file path and where to go
- persists log in a files
- Errors consist of error and fatal messages
- Info consists of info, warning, error, and fatal messages
Log Unit test
- Send a message of 4 levels
- Check that the messages are in the file
How does log4js handle logging from multiple locations?
- Is it going to be a problem?
Do tests have to/should be in the React app?
- test folder needs to be in the React app

### Feedback:
- Need to add another category to the log config for correct configuration
- Need some more documentation, maybe in the log config or as a `src/README.md`
- Test changes
  - Split testing the loggers into separate tests, one for info logger and one for the error logger
  - Add testing for what is not in the log files. i.e. make sure debug messages don't end up in either file and info and warning messages don't end up in the error file. 

## Followup:
- .babel.rc is a configuration file for the Babel package. "@babel/preset-env" is a provided preset config for Babel, this allows the use of latest JS feature without worrying about the target environment's support. For example, target env does not support the ES6 arrow function. This preset will automatically include the necessary plugin to transform the arrow function to equivalent code that the target env could run. Babel is used here to ensure Jest's tests can recognize imported modules from Vite's project.
- Log4js could handle logging from multiple locations and concurrent writing to a log file. It used streams in Node.js, which is designed to take on concurrency writes. That is all I know so far and I am comfortable with working with this level of abstraction. I could research more if required.

### Addressed Feedback:
- All feedback addressed (hopefully), see changes made below.

### Changes Made:
- Added error category to log error and above logs.
- Added docstrings in log-config.tsx explain how the loggers work with examples.
- Removed existing test and added two test files to check log messages per the above feedback suggestion.
- (Further changes after above) Update log config, its doc string and tests.

---
# Artifact Inspection: Mitchell Wagner
- GitHub Inspection Issue: [#92](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/92)
- GitHub Work Issue: [#100](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/100)
- Date of Inspection: February 6th, 2023
- Incremental Deliverable: 2

## Participants:
- Author: Mitchell Wagner
- Reader: Aesha
- Moderator/Recorder: Jesse
- Inspector: Zander

## Review Package:
Artifact to be inspected: [Fix bug with jest config](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/100)

### Work Overview:
There were errors ogiginally encountered with Tony, and later they were starting to show as general problems with 
Jest. This fix is designated to addresss those problems

### Challenges Addressed/Encountered:
1. Tony could not write tests, had to use babel
2. When writing tests with ts, they would fail
3. Jest config file was missing
4. Tests that broke were fixed

## Meeting Minutes:
### Reading:

- Read through the Pull-Request description to get full idea of what was being reviewed  
- Started reviewing the code 
  - Going over the jest.config.js
    - Fixing code as we go
  - Error-and-above-log-config.test.tsx 
    - No issues 
  - Info-and-above-log-config.test.txc
  

### Feedback:
- Found typescript inside a .js file
- Rename the possible config functions 
- Remove the commented out code that was for javascript 
- Use 'export const config' at the start of the function 

## Followup:
- Mitch is going to look into the changing of file types to see if it will still work 
- Will also look into changing the config name so we could possibly have more
- After style sheet is released, will change the export const if that is what we decide 

### Addressed Feedback:
- Having issues with converting .js into a .tsx
- Commented lines of code came from original documentation that was originally in Javascript, will be removed

### Changes Made:
- Removed commented out lines of code 
- Could not make .ts file or else required babel implementation.

---
# Artifact Inspection: Matthew Buglass
- GitHub Inspection Issue: [#87](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/87)
- GitHub Work Issue: [#49](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/49)
- Date of Inspection: TDB
- Incremental Deliverable: 2

## Participants:
- Author: Matthew Buglass
- Reader: Quinn Brown
- Moderator/Recorder: Mitchell Wagner
- Inspector: Jesse Haug

## Review Package:
Artifact to be inspected: 
- [Effective Code Review Documentation](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/wiki/Conducting-Effective-Code-Review)
- [PR template](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/50)

### Work Overview:
- Our initial code review was lacking in depth and discussion.
- I wrote down lessons that I've learned conducting code reviews in industry.
- As a consequence, much of the document is based on a similar document that we have at work.
- The documentation aims to align how we do code review and make sure it is not just a box to check.
- I also added a PR template to make it easy to "do the right thing"

### Challenges Addressed/Encountered:
- None to mention

## Meeting Minutes:
### Reading:
Started to review Conducting Effective Code Review
- It tells us what is a PR
- How to make a pull request 
- Important aspects of a pull request
- How to link the pull request
- How to close the pull Request
- How our team plans to format our pull request
- What the QA team vs Dev team does in each scenario for testing

Reviwing a pull request
- Established what needs to be done by the reviewer
- Tells us hat this should be a conversation not just an auto approval
- Jesse and Quin like how it looks and think it was well written

PR template
- To establish a standard way of writing PR
- Had to wait for ID2 to verify it was working due to not being in master
- Was officially used in ID2 and was well received
- Well written and clear

### Feedback:
No feedback, feature was very well written.
## Followup:
### Addressed Feedback:

### Changes Made:

---
# Artifact Inspection: Zander
- GitHub Inspection Issue: [#88](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/88)
- GitHub Work Issue: [#64](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/64)
- Date of Inspection: TBD
- Incremental Deliverable: 3

## Participants:
- Author: Zander
- Reader: Aesha
- Moderator/Recorder: Jesse
- Inspector: Mitchell

## Review Package:
Artifact to be inspected: [Create ESLint CI/CD](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/146)

### Work Overview:
- See PR comment [here](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/146)

### Challenges Addressed/Encountered:
- Finding an ESLint implementation to match our style guide. It was preferred to find an existing set of rules to closely match our style guide instead of reinventing the wheel. 
  - [Airbnb's React/JSX Style Guide](https://airbnb.io/javascript/react/) works well to enforce React standards.
  - [typescript-eslint](https://typescript-eslint.io) allows ESLint to work with TypeScript and includes many rules for TypeScript.
  - [ESLint Recommended Rules](https://eslint.org/docs/latest/rules/) includes more good practices.
  - [eslint-plugin-react](https://github.com/jsx-eslint/eslint-plugin-react) includes more React-based rules.
- Making linting accessible and not a hinderance to everyone. I tried to make our linting setup strict to prevent issues like the ID2 release, but easy enough to work with.
  - `npm run lint` command: This command should be used by all team members before pushing commits. It includes the `--fix` directive so ESLint will try to fix what it reasonably can. Other problems are descriptively reported in the console and need to be resolved manually.
  - CI/CD integration: 
      - Our CI/CD pipeline will run linting on PRs (like the build actions) with the same rules as when locally—except without the `--fix` directive. If there are any problems, the action will fail and prevent a merge. We can minimize these fails by running `npm run lint` before pushing commits and this action is meant as a last-resort catcher for problems that don't get caught prior.
      - As part of the linting CI/CD action, [reviewdog](https://github.com/reviewdog/reviewdog) has been implemented to leave PR reviews and make comments where listing errors occur. This is meant to be clear and show exactly where ESLint finds problems so you don't have to go searching.

## Meeting Minutes:
### Reading:
- This is covering the ES Linting, using the Airbnb's React TS Style guide. 
- Locally if you run it, it will fix issues, but remotely it does not change. 
- Most changes with this PR is fixing files already in the Project. 
- Does not check node modules.
- lots of formatting changes automated by the ES linter. 
- it ignores config files.
- Linter only runs on src files, does not run on the gherkins. 
- we are going to need to have error supression when creating vectors inside objects for efficiency.
- CI/CD runs ES Lint on any remote pushes, automatically making comments where there issues are if there are any.
- Enforces naming conventions so no more duplicate folder issues.


### Feedback:
- disable the prop spreading project wide.
### Changes Made:
- None, just have to disable the prop spreading rule because of the frequency we will be doing it.
---

# Artifact Inspection: Jesse Haug
- GitHub Inspection Issue: [#90](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/<90>)
- GitHub Work Issue: [#13](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/13)
- Date of Inspection: To be determined
- Incremental Deliverable: 3

## Participants:
- Author: Jesse 
- Reader: Mitchell
- Moderator/Recorder: Joe
- Inspector: Trang

## Review Package:
Artifact to be inspected: [Data Points in 3D Space](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/156)

### Work Overview:
For this ticket I was charged with the task of mapping 3D-data points to a graph and have their position always be 
accurately mapped out to the graph based on input. A side task was to remove the legacy code of my previous spike prototype. 

### Challenges Addressed/Encountered:
There were issues with the positioning of the Axis being off from its supposed starting position in the codebase. Turns out this 
was due to the fact that the Axis were wrapped in a group that had its position set, but the axis were also having their positions set 
as well. This was causing some sort of bug with the location being slightly off, making data points not appear in the right area based on 
the given data. 

## Meeting Minutes:
### Reading: 
Read through the artifacts description

- In dataPoints.tsx, he explained how he was asserting to make sure that the proper amount of data is given
- Proper position of axis starting points etc,… the % of the data passed in compared to max value of the pcas, etc…

- He went through the equation used in  dataPoints.tsx:
(((data[0] / max) * (scale * length)) / 2) + offset of AxisStartPoints position ( because if the axis are not at (0,0) because if they were the users would see it way below. So he moved the axis to the user for now as a working solution)

- Explained that he started by test each data point individually to make sure they all work as intended

- He removed the group fragments around the axis because it was offsetting the set position of the axis 


### Feedback:

- We could add one function to test all  data points positions instead of test one datapoint at a time.”

- We can also use a position generator (more on that if necessary)


## Followup:

- Assert.equals not being a function is still causing an issue

- We are still not able to use position labels because of the issue with Drei (we haven't figured how to fix that). He can’t comment it out because it would cause the whole graph to black out sohe  used some typescript suppression to avoid that.

- Change the axis starting position (if it is figured out) instead of the position of the user 

- Make a function that we can call back to test a datapoint’s position

### Addressed Feedback:



### Changes Made:


---
# Artifact Inspection: Aesha Patel
- GitHub Inspection Issue: [#89](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/89)
- GitHub Work Issue: [#139](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/139)
- Date of Inspection: March 16th, 2023
- Incremental Deliverable: ID3

## Participants:
- Author: Aesha
- Reader: Zander
- Moderator/Recorder: Matthew
- Inspector: Quinn

## Review Package:
Artifact to be inspected: [3D UI Mockup](https://app.vectary.com/p/3NwHzem8nFk1l4xDXZV1su), [Figma Prototype](https://www.figma.com/file/iIwlISnFTGghFbtVxN14J5/UI-Prototype?type=design&node-id=0%3A1&mode=design&t=fZbRkhsvzJk9cUbO-1)

### Work Overview:
I wireframed our web application on Figma and then converted it to 3D space using the Vectary platform. Each frame in Figma represents a control panel in Vectary that the user can interact with by moving around the space.

### Challenges Addressed/Encountered:
* Learning a new 3D modelling tool for the first time (a lot of trial and error!)
* Vectary is beginner-friendly but many advanced modelling and collaboration tools it offers requires subscription 
* Difficult to display text on labels and the axis in Vectary

## Meeting Minutes:
### Reading:
- Low-level and high-level (3D) mockups
- Drop-down menus with multi-select for fields
- Scree plot, number of PCA k's, and other PCA-specific information on the same panel
- Axis control modal
 - What is orientation in this sense? All axis are independent of each other for scale and orientation.
 - Similar tabbing as the data selection
- Modal selection to change colour and label of data points
 - What do we actually do with the label? Hove and show? Always show? Show in selection details?
- Good mockup, especially the Vectory 3D mockup
- What are colour and marker fields for?
 - In the spec, those are for a fourth dimension
- Might need to look into a SPIKE to get a modal working in VR. (Next iteration)

### Feedback:
- Can we add "Clear Dataset" and "Clear URL Field" buttons since those interactions are cumbersome in VR?
- Scree plot in the mockup have a chart
- Change the axis to be x, y, and z axis, marker, and colour
 - All have a tab
 - All have field select
 - Axes have scale and rotation sliders
 - Colour has colour selection options
 - Marker has shape and size scaling options

## Followup:
### Addressed Feedback:
- All feedback addressed, refer to changes below.

### Changes Made:
- Added two new buttons to initial panel for clearing URL field and loaded dataset
- Updated PCA panel to display scree plot chart
- Took out 'Space Settings' panel, and instead added scale and orientation sliders under each axis settings
- Added 2 new headers, 'Marker' and 'Colour', under 'Axis Controls' panel with appropriate colour and shape options for continuous/categorical datasets
---

# Artifact Inspection: Trang Nguyen
- GitHub Inspection Issue: [PR #216](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/216)
- GitHub Work Issue: [Issue #117](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/117)
- Date of Inspection: Mar 24, 2024
- Incremental Deliverable: 5

## Participants: 
- Author: Trang
- Reader: Tony
- Moderator/Recorder: Jesse
- Inspector: Matthew

## Review Package:
- Artifact to be inspected: [PR #216](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/216)

## Work Overview:
### Challenges Addressed/Encountered:
* Tests for components including a Text component are failing
### Meeting Minutes:
* Tony read through the summary that Trang wrote for the inspection for ticket 117
* Issue was fixed by downloading the font to the repository/ specifying a URL on where to find the font 

#### Reading:
* Font was downloaded/got from a url specified in file sans-serif.normal.100.woff
* Looking at the tests, where MockServer would listen, reset handlers, and close
* Axis Tests were changed to handle these changes. 
* MockServer.tsx is using setupServer to act like a server 
* 'fs' was set up inside MockerServer.tsx to read the font file that we have created inside node
* Creation of setup environment variable to get rid of an error/warnings about not being configured to the react/app environment
 
#### Feedback:
* possible issue with the group tags surrounding the axis throwing off the positioning
* Maybe delete the commented-out code for the mockup

### Followup:
* Everything else looks good, fixes the issue quite well

#### Addressed Feedback:
* group does not affect these axis positions. 

#### Changes Made:
* Deleted commented code

# Artifact Inspection: Quinn Brown
- GitHub Inspection Issue: [#93](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/93)
- GitHub Work Issue: [#199](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/issues/199)
- Date of Inspection: April 1, 2024
- Incremental Deliverable: 5

## Participants:
- Author: Quinn
- Reader: Jesse
- Moderator/Recorder: Matthew
- Inspector: Mitch

## Review Package:
Artifact to be inspected: [Smoke Test for Display Points](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/pull/235)

### Work Overview:
Did not have smoke tests created. Needed a way to have “automatic smoke testing” with a human in the loop. Using the test hooks created by Mitch, I implemented a smoke test for displaying data points on a graph.

### Challenges Addressed/Encountered:
After creating my first one and becoming familiar with how our smoke tests are going to work it, I was able to adjust code with test hooks and create a test file to run once the human has run the test loop. A problem I had was accessing the data that is with the point. I was able to access the position of the data and made a test case with that.

## Meeting Minutes:

### Reading:
- Created and added smoke tests using the custom test hooks
- The hook goes to the browser's local storage, which can then be downloaded as a file
- Writing test data
- Expect logs to be truthy
- Tests for 
   - Datapoint select
   - Hove with remote
   - Datapoint is rendered
   - Correct data is displayed when selecting points
 
### Feedback:
- Works well and was run locally to confirm
- Add testing for specific data point selection

## Followup:

### Addressed Feedback:
- Added a test for selecting a specific data point

### Changes Made:
- Added a test for selecting a specific data point