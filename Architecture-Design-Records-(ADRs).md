[Guide on Writing ADRs](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

# 1. Initial Architecture Prototype
![image](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/66387098/6dfe9092-6622-44ea-a8f9-05936c40ea69)

## Context
This architecture design serves as the foundational blueprint for the web application. Given a short approximate 3-month window designated for development, the primary objective is to create a simple yet effective architecture.

## Decision
* The web application will be serverless. PCA computations will be executed directly on the Oculus device's browser.
* The web application will be hosted on Firebase.
* The developers will use ReactXR - a React renderer for Three.js's 3D objects for Front-End.
* The developers will leverage Vite - a web app build tool to set up the project quickly.

## Status
Accepted

## Consequences
* Positive Outcomes:
  * High responsiveness with PCA done on Oculus.
  * Firebase hosting provides secure HTTPS connection, analytics, performance monitoring extensions and easy integration of a database and user authentication if future requirements necessitate.
  * Efficient web development process using Vite.

* Negative Outcomes and Mitigations:
  * Risk: Lag with large datasets on Oculus.
    * Mitigation: Offload computations to a server using node.js.

* Future Considerations:
  * Continuous monitoring and assessment of PCA performance on the Oculus.

