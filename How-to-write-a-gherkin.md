## Gherkin Syntax

We are using gherkins to define our test cases. Gherkins have been shown
to greatly improve the developer-to-client understanding of not only
how tests are being run but the expected functionality. Gherkins allow both
developers and also clients to run the same tests without the client needing
to fully understand how code works. 

here is a full sample of how gherkins look, with some comments, take a look
at specflow for some more examples and a gherkin writing tool.
https://specflow.org


Feature: DataLoad -> All features should have a brief title of what is tested

Simple calculator for adding two numbers -> description of the feature

@mytag   -> These tags can be given to differentiate any samples, UI, Backend, etc
Scenario: Load Data To App -> what the specific test is
Given I have loaded the web -> the thing that must have happened before the test
And I have clicked the load data button
When i select a data set -> what action is being performed
Then the application should display the graph -> assertion to verify true or false

- Scenario VS scenario outline:
scenarios give the application data in the step itself
where scenario outline receives a parameter
EX.

Scenario
Given i have entered "example" into the box --> inserts the string example
Scenario Outline
Given i have entered "<word>" into the box --> each variable from list is tested

| word    |
| hello   |
| example |

@mytag
Scenario Outline: Add two numbers
Given I have entered <First> in the calculator
And I have entered <Second> into the calculator
When I press add
Then the result should be <Result> on the screen

Examples:
  | First | Second | Result |
  | 50    | 70     | 120    |
  | 30    | 40     | 70     |
  | 60    | 30     | 90     |


All gherkin tests follow the same format, steps can be repeated.

Given
When
Then
And


If we are writing 5 tests for the same thing and all tests have the same
background such as they have to be loaded into a website
we can use the background tab, all sub taps will then have the same
base steps as the background.

Background:
Given that I am in the web app
And have loaded to the homescreen
And have loaded the data





## Full Example

Feature: DataLoad

  Data input system to load onto Meta Quest

  @data
  Background:
    Given that I am in the web app
    And have loaded to the home screen
    And have loaded the data

  @data
  Scenario: Load Data To App
    Given I have loaded the web
    And I have clicked the load data button
    When I select a data set
    Then the application should display the graph

  @data
  Scenario Outline: Add Two Numbers
    Given I have entered <First> in the calculator
    And I have entered <Second> into the calculator
    When I press add
    Then the result should be <Result> on the screen

    Examples:
      | First | Second | Result |
      | 50    | 70     | 120    |
      | 30    | 40     | 70     |
      | 60    | 30     | 90     |

