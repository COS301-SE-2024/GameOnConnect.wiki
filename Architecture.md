# 6 Architectural Requirements
 ## 6.1 Non-functional Requirements
 ## 6.2 Quality requirements
 ### 6.2.1 Performance
 **Specification:**

 Performance of the system is critical for providing a smooth experience. Users expect
 minimal loading times and minimal lag to ensure that they can quickly access their
 profiles, find friends, and jump into gaming sessions without delay. For a social gaming
 platform like GameOnConnect, where real-time interactions are essential, optimized
 performance enhances user engagement and satisfaction.

 **Quantification:**

 Performance can be quantified by measuring the average response time for key user
 interactions, such as profile creation, friend connections, and game searches. Addi
tionally, the system’s throughput and resource utilization should be assessed to ensure
 optimal performance. The maximum processing time for operations like loading user
 profiles and initiating real-time chat sessions can serve as specific metrics for perfor
mance evaluation.

 ### 6.2.2 Reliability
 **Specification:**

 Reliability of the system ensures that users can trust the platform for their gaming
 needs. Stable server connections guarantee uninterrupted access to profiles, friend lists,
 and messaging features. Reliable message delivery in real-time chat is essential for
 coordinating gaming sessions, while accurate scheduling ensures that users can plan
 their gaming activities with confidence. Consistent performance builds trust and loy
alty among users, encouraging continued usage of the platform.

 **Quantification:**

 Reliability can be quantified by measuring the mean time between system failures
 (MTBF) and the mean time to recovery (MTTR). Additionally, tracking the num
ber of critical failures per month, such as server crashes or data corruption incidents,
 provides insight into the platform’s reliability. Ensuring a high MTBF and a low MTTR
 demonstrates the platform’s ability to prevent and recover from failures efficiently.

###  6.2.3 Usability
** Specification:**

 Usability directly impacts user satisfaction and adoption rates. A user-friendly interface
 and intuitive design makes it easier for users to navigate the platform, connect with
 friends and discover new gaming content. This insures we cater to both experienced
 and novice gamers.

**Quantification:**

 Usability can be quantified through user satisfaction surveys and usability testing. Met
rics such as the average time taken to complete common tasks, the number of clicks
 required to access features, and the frequency of user errors provide valuable insights
 into the platform’s usability. Additionally, tracking user retention rates and engagement
 metrics helps assess the long-term usability of GameOnConnect.

###  6.2.4 Scalability:
 **Specification:**

 Scalability of the system ensures that the platform can accommodate a growing user
 base and increasing demands without sacrificing performance or user experience. As
 the popularity of GameOnConnect grows, the system must scale seamlessly to support
 additional users and gaming sessions. This involves designing a scalable architecture,
 efficient database management, and optimizing server resources.

** Quantification:**

 Scalability can be quantified by measuring the platform’s ability to handle concurrent
 users .Load testing can simulate peak usage scenarios to evaluate how the system per
forms under heavy traffic. Metrics such as response times, server resource utilization,
 and throughput help assess the platform’s scalability and identify potential bottlenecks.

###  6.2.5 Compatibility:
** Specification:**

 Compatibility ensures that the Android app can reach a wide audience and provide a
 consistent experience across different devices and screen sizes. Compatibility issues can
 lead to user frustration and hinder adoption rates.

** Quantification:**

 Compatibility can be quantified by testing the app on various Android devices with
 different screen resolutions and hardware specifications. Metrics such as app launch
 times, UI responsiveness, and compatibility rates across devices provide insights into
 the app’s compatibility. Additionally, tracking user feedback and reviews related to
 compatibility issues helps identify areas for improvement.

###  6.2.6 Interoperability:
** Specification:**

 Interoperability enables seamless integration with external APIs and services, expand
ing the platform’s functionality and content offerings. Integration with APIs like the
 RAWG Video Games Database API enhances the gaming experience for users by pro
viding access to a diverse range of games. Adherence to API documentation and robust
 error handling ensures reliable communication with external services, enriching the user
 experience and driving engagement.

 **Quantification:**

Interoperability can be quantified by assessing the success rate of API calls and in
tegration tests. Metrics such as the number of successful API requests, error rates,
 and latency times provide insights into the platform’s interoperability with external
 services. Additionally, tracking user engagement with integrated features and content
 helps evaluate the effectiveness of interoperability efforts.

##  6.3 Architectural Pattern
##  6.4 Architectural Constraints
##  6.5 Design Pattern