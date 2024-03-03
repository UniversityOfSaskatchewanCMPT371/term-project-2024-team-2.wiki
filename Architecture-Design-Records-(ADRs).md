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

# 2. Data Model 
![ID1-Data-Model](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/60230689/66a0b96e-697e-4730-a357-c1f4e9ff66ab)


## Data handling process:
1. Read CSV data file
2. Create the Plot component. It will be responsible for generating and rendering the plotted data.
3. The Plot component will generate each Axis component.
4. The Plot component will generate all Datapoint components.

The current data model is in the initial design phase. There will be future updates to include further detail. We are currently exploring the use of IndexedDB within the browser for storing formulated data. The goal is to have an extensible plot implementation that can be used with a wide variety of data inputs, including both nominal and categorical data.

# 3. Sequence Diagram

![data_flow_sequence_diagram](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/60230689/ddb02b64-8a71-40b7-a4b6-5b627f6e1588)

## Context
This sequence diagram serves to guide our implementation of the interfaces between models and describes how requests are handled.

## Decision
* Browser memory and IndexedDB will serve roles and relationships similar to L1 and L2 caches
* When we get a request for column data if they are already present in our instantiate DataPoints, we return that data and don't hit Indexed DB. 
* If we don't have the data in the DataPoints we get it from IndexedDB. 
* If getting new data from IndexedDB could overflow browser memory, we drop columns from our DataPoint instantiation before querying IndexedDB.

## Status
Approved

## Consequences
* Positive Outcomes:
  * Ability to analyze a large number of data points without a server or database backing

* Negative Outcomes and Mitigations:
  * Risk: If IndexedDB doesn't allow for partial queries, we have to load everything into browser memory anyway
    * Mitigation 1: re-think data storage to vectorize the storage of the data
    * Mitigation 2: Move to a 3-tier architecture that can reduce browser memory load

* Future Considerations:
  * How realistic is the scalability of IndexedDB
  * If a future goal is to allow for concurrent analysis of a dataset, the architecture would have to migrate to server-size storage.

# 4. Component Diagram
![Components Diagram](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/94843824/31d4ace7-3ff3-4bd3-a2c8-ed5a25a7b8bc)

## Context:
This component diagram shows a high level of interaction and dependence of major components in this system.

## Tobe Adressed:
- Will the data be processed dynamically or preprocessed?
- Where to store the processed data as cache? 
## Status:
Under review 


# 5. Data Access Layer (DAL) Abstraction Design

![data_flow_sequence_diagram](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/60230689/5939d557-8582-4dd8-a005-f2500049d9e7)

## Context
The abstract the backed data access from the application, and ensure consistency of data interactions we require a design specification for how our data layer will be interacted with, and how it will interact with IndexedDB.

## Decision
* For right now, we are not going to worry about multiple data sources, as we are uncertain how performant IndexedDB is. So we will only build out IndexedDB interactions, and expand upon it if we need more performance.
* Dextie is a library found by Trang that simplifies interactions with IndexedDB and will be the interface that we interact with.
* DAL interface will provide interfaces for saving data, listing available columns to plot, retrieving plottable data, and retrieving PCA columns.
* The DAL may call processing pipelines and PCA functionalities defined elsewhere, depending on the call
* Store data column-wise for retrieval
* Store standardized data (0 centered with a standard deviation, $sd$, of 1) to expedite PCA calculations (partial solution caching). Data standardization is the last stage at which the columns subject to PCA are independent of one-another. Therefore, by storing the standardized version of the dataset, we can expedite the calculation of PCA matrices.
* We track the following in a look-up table to aid in reducing the time and retrievals required to standardize the input data.
$$n=\sum_{i=1}^{n}1$$
$$S1=\sum_{i=1}^{n}x_i$$
$$S2=\sum_{i=1}^{n}x_i^2$$
$$avg=\frac{S1}{n}$$
$$sd=\sqrt{\frac{S2}{n}-\left(\frac{S1}{n}\right)^2}$$
* Once a PCA analysis has been determined to be useful and appropriate, those columns can be saved by calling the same data storage routines as when loading in the dataset

## Status
Under Review

## Consequences
* Positive Outcomes:
  * Layer abstraction simplifies data access 
  * Internally, can be easily extended for more complex caching operations
  * Storing data column-wise allows us to retrieve the minimum amount of data necessary for the operation

* Negative Outcomes and Mitigations:
  * Risk: IndexedDB is still too slow
    * Mitigation 1: Implement some more complex caching procedures behind the DAL interface

# 6. Flow Diagram

![ID3-371FlowDiagram](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/118713898/4ecdc012-51e0-4a93-909d-1ae6fe27c7c0)

## Context
This is a Flow diagram throwing the process in which a user enters the program to the point where they exit the program. It does not cover all uses case
or possibilities, just one.

![ID3-371FlowDiagram](https://github.com/UniversityOfSaskatchewanCMPT371/term-project-2024-team-2/assets/118713898/4ecdc012-51e0-4a93-909d-1ae6fe27c7c0)


## Process Plan (this case) 

* Right now we have it planned that the first thing the user does is enter in the CSV file that they wish to view via URL or Local. 
* User then chooses what fields will be used for the PCA. 
* After user decides the graph will start calculating PCA and the axis will render on screen/ 
* Data points then show up, allowing for selection to see data. 
This may change as development goes on and we see possible limitations and wait times from IndexedDB. 


