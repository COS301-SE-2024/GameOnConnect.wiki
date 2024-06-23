#  Architecture
 ## 1 Non-functional Requirements
## 2. Architecture Design Strategy
For our social gaming platform, “GameOnConnect,” We chose the decomposition strategy. This approach involves breaking down the system into smaller, manageable subsystems and components. Here’s why it aligns well with GameOnConnect:

    ### 1. Modularity and Maintainability:
        * By dividing  the platform into subsystems like user profiles, friend connections, and game features, we achieve modularity.
        * Each component can be developed, tested, and maintained independently, making our codebase more manageable.

> 1.	Modularity and Maintainability:
> > * By dividing  the platform into subsystems like user profiles, friend connections, and game features, we achieve modularity.
> > * Each component can be developed, tested, and maintained independently, making our codebase more manageable.
> 2.	Parallel Development:
> > * Different team members can work concurrently on different subsystems.
> > * This speeds up development and allows us to deliver features faster.
> 3.	Reuse and Scalability:
> > * Components can be reused across multiple parts within our platform.
> > * As “GameOnConnect” grows, we can scale individual subsystems without affecting the entire system.

 ## 2 Quality requirements
 ### 2.1 Performance
 **Specification:**

 Performance of the system is critical for providing a smooth experience. Users expect minimal loading times and minimal lag to ensure that they can quickly access their profiles, find friends, and jump into gaming sessions without delay. For a social gaming platform like GameOnConnect, where real time interactions are essential, optimized performance enhances user engagement and satisfaction.

 **Quantification:**

 Performance can be quantified by measuring the average response time for key user interactions, such as profile creation, friend connections, and game searches. Additionally, the system’s throughput and resource utilization should be assessed to ensure optimal performance. The maximum processing time for operations like loading user profiles and initiating real-time chat sessions can serve as specific metrics for performance evaluation.

 ### 2.2 Reliability
 **Specification:**

 Reliability of the system ensures that users can trust the platform for their gaming needs. Stable server connections guarantee uninterrupted access to profiles, friend lists, and messaging features. Reliable message delivery in real-time chat is essential for coordinating gaming sessions, while accurate scheduling ensures that users can plan their gaming activities with confidence. Consistent performance builds trust and loyalty among users, encouraging continued usage of the platform.

 **Quantification:**

 Reliability can be quantified by measuring the mean time between system failures (MTBF) and the mean time to recovery (MTTR). Additionally, tracking the number of critical failures per month, such as server crashes or data corruption incidents, provides insight into the platform’s reliability. Ensuring a high MTBF and a low MTTR demonstrates the platform’s ability to prevent and recover from failures efficiently.

###  2.3 Usability
 **Specification:**

 Usability directly impacts user satisfaction and adoption rates. A user-friendly interface and intuitive design make it easier for users to navigate the platform, connect with friends and discover new gaming content. This insures we cater to both experienced and novice gamers.

**Quantification:**

 Usability can be quantified through user satisfaction surveys and usability testing. Metrics such as the average time taken to complete common tasks, the number of clicks required to access features, and the frequency of user errors provide valuable insights into the platform’s usability. Additionally, tracking user retention rates and engagement metrics helps assess the long-term usability of GameOnConnect.

###  2.4 Scalability:
 **Specification:**

 Scalability of the system ensures that the platform can accommodate a growing user base and increasing demands without sacrificing performance or user experience. As the popularity of GameOnConnect grows, the system must scale seamlessly to support additional users and gaming sessions. This involves designing a scalable architecture, efficient database management, and optimizing server resources.

**Quantification:**

 Scalability can be quantified by measuring the platform’s ability to handle concurrent users. Load testing can simulate peak usage scenarios to evaluate how the system performs under heavy traffic. Metrics such as response times, server resource utilization, and throughput help assess the platform’s scalability and identify potential bottlenecks.

###  2.5 Compatibility:
 **Specification:**

 Compatibility ensures that the Android app can reach a wide audience and provide a consistent experience across different devices and screen sizes. Compatibility issues can lead to user frustration and hinder adoption rates.

**Quantification:**

 Compatibility can be quantified by testing the app on various Android devices with different screen resolutions and hardware specifications. Metrics such as app launch times, UI responsiveness, and compatibility rates across devices provide insights into the app’s compatibility. Additionally, tracking user feedback and reviews related to compatibility issues helps identify areas for improvement.

###  2.6 Interoperability:
**Specification:**

 Interoperability enables seamless integration with external APIs and services, expanding the platform’s functionality and content offerings. Integration with APIs like the RAWG Video Games Database API enhances the gaming experience for users by providing access to a diverse range of games. Adherence to API documentation and robust error handling ensures reliable communication with external services, enriching the user experience and driving engagement.

**Quantification:**

Interoperability can be quantified by assessing the success rate of API calls and integration tests. Metrics such as the number of successful API requests, error rates, and latency times provide insights into the platform’s interoperability with external services. Additionally, tracking user engagement with integrated features and content helps evaluate the effectiveness of interoperability efforts.

##  3 Architectural Pattern
##  4  Constraints

### Platform Constraint:
* The system should be accessible via an Android app. 
* The app should be responsive , ensuring compatibility and a uniform experience across different screen sizes and devices.

### Performance Constraint:
* The app should perform well, with short loading times and minimal lag.

### Integration Constraint:
* Integrating with external APIs (such as the RAWG Video Games Database API) introduces constraints related to data formats, endpoints, and rate limits.

##  5 Design Pattern

### Singleton
The Singleton pattern ensures that a class has only one instance and provides a global point of access to it. In GameOnConnect the Singleton pattern is used to ensure that only one instance of the Firebase authentication service exists throughout the application. This guarantees that the authentication state is consistent and accessible from anywhere in the app.

### Factory
The Factory pattern provides an interface for creating objects without specifying the exact class of the object that will be created. This is particularly useful for creating different types of events in a flexible and maintainable way.

### Mediator
The Mediator pattern defines an object that encapsulates how a set of objects interact. This pattern is useful for managing complex communications between group chats and events, ensuring a centralized control point for these interactions.

### Command
The Command pattern is used to encapsulate a request as an object, allowing for parameterization of clients with queues, requests, and operations. It supports undoable operations and helps in implementing a history of executed commands. This is useful for scheduling events, where each session can be treated as a command that can be executed, undone, and logged.

