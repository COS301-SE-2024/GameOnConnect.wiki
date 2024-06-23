## Front End


### Flutter


#### What is Flutter

Flutter is a Google open-source framework for building beautiful, natively compiled, multi-platform applications from a single codebase.  Flutter allows developers to design applications for multiple platforms, including the web, IOS and Android by constructing a UI with “widgets” provided by Material.  Flutter is implemented using the Dart language.


#### Pros and cons


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Flutter is cross-platform, so creating a front-end for multiple platforms at once is easy and seamless.
   </td>
   <td>Flutter and Dart is a new framework and language to be learned by the team.  This will lead to us having to spend more time learning the language and figuring out the basics.
   </td>
  </tr>
  <tr>
   <td>Flutter is fast.  Flutter code compiles to ARM or Intel machine code as well as JavaScript, for fast performance on any device.
   </td>
   <td>It is harder to add platform-specific functionality, because of the cross-platform nature of Flutter.
   </td>
  </tr>
  <tr>
   <td>Flutter uses hot-reloaded for maximum efficiency when creating interfaces.  It is therefore productive and easy to quickly see changes made to the code.
   </td>
   <td>Flutter is relatively new compared to other frameworks and technologies, which means it might have fewer best practices established and less community support than other technologies
   </td>
  </tr>
  <tr>
   <td>The flexibility of Flutter allows developers to design the interface in any way they want.  Colours, layouts, fonts and components can be customized to our liking and to fit the theme of our application.
   </td>
   <td>Flutter apps tend to be larger than other apps, which can prove to be a challenge to cater for a larger user base.
   </td>
  </tr>
  <tr>
   <td>Flutter provides us with a new opportunity to learn a new language and expand our knowledge as developers.
   </td>
   <td>Flutter tries to mimic native UI components, but since it uses Material Design by Google, there might be slight differences in how these components are used and implemented, making it harder for developers to implement and users to use.
   </td>
  </tr>
  <tr>
   <td>Flutter is trusted by many as a framework for front-end development.
   </td>
   <td>The libraries and plugins for Flutter might be lacking, since it is a relatively new framework, so it could be harder to implement some functionalities if no libraries are available to support the functionality.
   </td>
  </tr>
  <tr>
   <td>Flutter has seamless integration with different Google services like the Play Store, Firebase and Google Ads (to name a few).
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Flutter provides a lot of support to the community.  The community also allows us as developers to import custom widgets and packages if we need to.
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for architectural requirements


##### Performance

Flutter apps are compiled directly to native ARM code, which significantly enhances performance.


##### Scalability

Flutter’s widget-based architecture allows for the creation of complex UIs by composing small, reusable widgets, making it easier to scale applications.


##### Usability

The fact that Flutter can be used to create the same interface for different platforms improves usability for the system which allows more users to use the app and have a good user experience.


##### Compatibility

Flutter maintains backward compatibility, ensuring older code continues to work with new versions.  A rich ecosystem of plugins allows Flutter apps to integrate with various platforms and services seamlessly.


### React


#### What is React

React is one of the most popular JavaScript frameworks.  React is used to create user interfaces for the Web and native applications.  React lets you build interfaces with the use of components that use JSX, a JavaScript syntax extension.


#### Pros and cons


<table>
  <tr>
   <td>Pros 
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>React allows developers to develop web applications as well as native applications, like Android and IOS.
   </td>
   <td>Even though React is based on JSX which is based on JavaScript, there is a steep learning curve, because we have to learn how JSX works.
   </td>
  </tr>
  <tr>
   <td>React is a very popular front-end framework, which means that there is a lot of community support and libraries to use.
   </td>
   <td>React is a rapidly changing exosystem, which means that we will have to constantly keep up with new updates for the technology.  This could be time-consuming.
   </td>
  </tr>
  <tr>
   <td>React is based on JSX, which is a syntax extension of JavaScript.  Since we are already familiar with JavaScript, the syntax of React could be more familiar to us.
   </td>
   <td>It could become quite complex to manage different states of React components when the application grows in size and functionality.
   </td>
  </tr>
  <tr>
   <td>React is very modular since it uses components to build interfaces.  These components can be developed independently of each other which improves the separation of concerns.
   </td>
   <td>React is only a front-end framework and not a full-stack architecture.  This will lead to us having to learn other technologies like Next.js or Remix to implement a full-stack application.
   </td>
  </tr>
  <tr>
   <td>React makes it easy to develop dynamic interfaces where data is dynamically changed and shown.
   </td>
   <td>Although React allows developers to design interfaces for the web as well as native applications, there isn’t a way to use the same code for all platforms.  Different code has to be written for different platforms to cater for that specific platform.
   </td>
  </tr>
  <tr>
   <td>React can be added to existing HTML pages, making it easy to add new components to be rendered on HTML pages
   </td>
   <td>React has some performance issues when developers do not fully understand the rendering behaviour of React.  Optimization of performance requires a very deep understanding of React, otherwise, some performance bottlenecks may occur.
   </td>
  </tr>
  <tr>
   <td>React will allow us to learn one of the most popular front-end libraries.  This will allow us to broaden our skill-set
   </td>
   <td>React highly depends on external libraries to build a good and well-functioning application.  This can lead to dependency management issues and increased maintenance overhead.
   </td>
  </tr>
</table>



#### Support for architectural requirements


##### Performance

React uses a virtual DOM to minimize the amount of changes made to the physical DOM, which can be time-consuming and lead to performance issues.  React also allows for code-splitting that causes only necessary parts of the application to load, which speeds up loading times.


##### Scalability

The use of React allows for scalability since the app is broken down into separate, manageable components that form part of the interface.  This makes it easy to manage large applications like a social media app for gamers.  


##### Usability

React improves the usability of an application by providing ways to manage different UI components based on their state.


##### Compatibility

With React Native, the same React skills can be used to develop mobile applications for both iOS and Android.  React also maintains backward compatibility with older versions, which helps in gradual upgrades to the technology without breaking existing functionality.


### Ionic


#### What is Ionic

Ionic is an open-source mobile UI toolkit for building modern, high-quality cross-platform mobile apps from a single code base in React, Vue, Angular or no framework at all.  Ionic provides a large library of pre-styled UI components that change their look based on the platform.


#### Pros and cons


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Ionic is performant because it is specifically designed to be fast by default.
   </td>
   <td>Compatibility issues can occur when using third-party plugins or libraries.
   </td>
  </tr>
  <tr>
   <td>Ionic has a large library of pre-designed UI mobile components.  It is therefore not needed to design components from scratch
   </td>
   <td>Debugging in Ionic can be difficult and time-consuming 
   </td>
  </tr>
  <tr>
   <td>Ionic is designed to be a framework for mobile applications.  Since we are primarily designing a mobile application, Ionic will have functionalities and components that can aid in this mobile development.
   </td>
   <td>Ionic does not support hot reloading or live reloading.  It can therefore be difficult to add new changes to the app without the ability to see the changes in real time.
   </td>
  </tr>
  <tr>
   <td>Ionic is cross-platform that allows interfaces to be developed from a single shared codebase.  This will allow us to create interfaces for both Android and IOS.
   </td>
   <td>The app can become very large when the code of HTML, CSS and Javascript is used with external libraries, on top of the native ones like Cordova or Capacitor
   </td>
  </tr>
  <tr>
   <td>Ionic gives functionality for light and dark mode by default, which eliminates the need to spend a lot of time on this functionality.
   </td>
   <td>Ionic has to be used in conjunction with another front-end framework like React, Angular or Vue.  This means that the team will have to work with both technologies and learn both of them.
   </td>
  </tr>
  <tr>
   <td>Ionic supports multiple frameworks to be used in conjunction.  This will therefore not limit us to using a specific framework like React or Angular.  
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>A lot of native plugins and libraries exist to build an application for a specific platform with helpful functionalities like camera and share.
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for architectural requirements


##### Performance

Ionic apps run within a WebView, which has been optimized over time to provide better performance. Recent versions use modern WebViews that are faster and more efficient.  Ionic supports lazy loading, which delays loading non-critical resources at startup, improving initial load times.


##### Scalability

Ionic encourages the use of modular components, making it easier to scale applications by breaking them into manageable parts.  When using Ionic with Angular, Ionic benefits from Angular’s tool to build scalable applications


##### Usability

Ionic provides UI components that follow the design guidelines of both iOS and Android, enhancing user experience.


##### Compatibility

Since Ionic is built on standard web technologies, it ensures compatibility with a wide range of devices and platforms.  Ionic also allows for backwards compatibility with older versions, which allows for smooth upgrades.

## Back End


### Firebase


#### What is Firebase

Firebase is a set of cloud computing services and application platforms that are developed and provided by Google.  It hosts different services and technologies like databases, services, authentication, and integration for a variety of different applications.  It helps developers create full-stack applications by automating common development tasks and providing technologies like Firestore and AI to enhance user experiences.


#### Pros and cons


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Firebase provides reliable and extensive databases like Cloud Firebase, a NoSQL database that allows for quick queries and real-time updates.
   </td>
   <td>Firebase is a closed-source platform, which means that developers are not able to change the code that Firebase uses to provide its services.  This means that these services cannot be changed by us to suit our app development needs
   </td>
  </tr>
  <tr>
   <td>Google Analytics is a tool provided by Google that becomes seamless to integrate when it is used with Firebase.  Firebase therefore provides an easy and efficient way to use Google Analytics for the app.
   </td>
   <td>Firebase can become an expensive option when more advanced features are needed to develop the app.  The free plan of Firebase only provides basic services that do not include extensive features.  This can become a problem when we need to use these advanced features.
   </td>
  </tr>
  <tr>
   <td>Firebase has excellent integration with Flutter since they are both developed by Google.  If Flutter is chosen as the technology used for the front end, it can therefore be integrated seamlessly with the front end.
   </td>
   <td>Firebase uses NoSQL databases and therefore does not provide any support for relational databases.
   </td>
  </tr>
  <tr>
   <td>Firebase provides multi-platform authentication that allows server-side services to verify users before using a Firebase application.  This provides a trustworthy and secure way to make sure that users have the needed security when using the app.
   </td>
   <td>There are usage limits set in place for Firebase databases like having a limit of one million concurrent connections and slow queries depending on these connections.
   </td>
  </tr>
  <tr>
   <td>Firebase has machine-learning capabilities like labelling images and detecting faces.  This will allow us to implement powerful AI tools for the app later down the line.
   </td>
   <td>Firebase is restricted to being used on Google Cloud, therefore it cannot be used on other cloud services like AWS or Azure.
   </td>
  </tr>
  <tr>
   <td>Firebase is a good technology to use for newer less experienced developers as it provides a free plan to use at the start of developing an application.
   </td>
   <td>
   </td>
  </tr>
</table>



### Supabase

Supabase is a free and open-source alternative to Firebase.  It hosts services like a Postgres database, authentication, instant APIs, edge functions, etc.


<table>
  <tr>
   <td>Pros 
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Supabase is very easy to set up and has a simple interface to control the back end as needed.
   </td>
   <td>Supabase is relatively new, meaning that there might be more bugs than other services and less community support.
   </td>
  </tr>
  <tr>
   <td>Supabase has real-time data synchronization in databases, meaning that changes in the database will automatically reflect in the application.
   </td>
   <td>The documentation for Supabase is more lacking than other, well-known technologies like Firebase.  It could lead to more time being spent to understand and learn the technology
   </td>
  </tr>
  <tr>
   <td>Supabase has a lot of features like instant APIs, file storage and built-in authentication and authorization for users.
   </td>
   <td>As the application scales, the free tier of Supabase might not be sufficient and can therefore lead to increased costs of development 
   </td>
  </tr>
  <tr>
   <td>Supabase is scalable as it is built on a powerful PostgreSQL database system.  It also handles hosting and scaling which further improves scalability.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Supabase is open-source, meaning that the code of the system can be inspected and a growing community can help with issues and share knowledge.
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for architectural requirements


### AWS Amplify


#### What is AWS Amplify

AWS Amplify is a set of tools and services provided by Amazon Web Services (AWS) designed to help developers build, deploy, and manage mobile and web applications quickly and efficiently. It offers a comprehensive development environment that includes front-end and back-end development tools, hosting, and integration with other AWS services.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Comprehensive Suite of Tools: AWS Amplify offers a complete suite of tools for front-end and back-end development, including authentication, storage, APIs, and hosting.
   </td>
   <td>Complexity: For smaller projects or teams without AWS experience, the breadth of services and configurations can be overwhelming.
   </td>
  </tr>
  <tr>
   <td>Scalability: Built on AWS infrastructure, Amplify can scale with your application as it grows, handling increased traffic and data effortlessly.
   </td>
   <td>Cost: While Amplify's pricing is competitive, costs can escalate quickly with increased usage and additional AWS services.
   </td>
  </tr>
  <tr>
   <td>Flexibility: Amplify supports multiple front-end frameworks like React, Angular, and Vue, and is also compatible with mobile platforms such as iOS and Android.
   </td>
   <td>Vendor Lock-In: Heavy reliance on AWS services can lead to vendor lock-in, making it challenging to migrate to other platforms in the future.
   </td>
  </tr>
  <tr>
   <td>GraphQL Support: Amplify provides robust support for GraphQL via AWS AppSync, allowing for efficient and flexible data queries.
   </td>
   <td>Learning Curve: Amplify requires a solid understanding of AWS infrastructure and services, which might pose a learning curve for new developers.
   </td>
  </tr>
  <tr>
   <td>Seamless Integration with AWS Services: Amplify integrates seamlessly with other AWS services like Lambda, DynamoDB, and S3, providing a powerful and cohesive development ecosystem.
   </td>
   <td>Regional Availability: Some AWS services might not be available in all regions, which can limit the deployment options for global applications.
   </td>
  </tr>
  <tr>
   <td>Security: AWS Amplify includes built-in security features, such as multi-factor authentication and fine-grained access control.
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for Architectural Requirements


##### Firebase

Firebase provides extensive support for developing and scaling modern applications, especially when paired with Google Cloud's infrastructure. It is ideal for real-time applications, thanks to its NoSQL database and integration with Google services.


##### Supabase

Supabase offers a robust and scalable backend built on PostgreSQL, with a focus on ease of use and real-time capabilities. As an open-source platform, it provides flexibility and transparency, making it suitable for developers who prefer open-source solutions.


##### AWS Amplify

AWS Amplify excels in providing a comprehensive and scalable development environment, leveraging the vast infrastructure and services of AWS. It is well-suited for applications requiring high scalability, flexibility, and integration with a wide range of AWS services.


## Testing


### Flutter's Built-in Test Suite

Flutter's built-in test suite is an integrated testing framework provided by the Flutter SDK. It allows developers to write and run unit tests, widget tests, and integration tests for Flutter applications. This suite ensures that the different parts of the Flutter app function as expected.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Integrated with Flutter SDK: No need for additional setup; it comes bundled with Flutter, ensuring seamless integration.
   </td>
   <td>Learning Curve: While comprehensive, the variety of testing options can present a learning curve for new developers.
   </td>
  </tr>
  <tr>
   <td>Comprehensive: Supports various types of testing (unit, widget, and integration) within the same framework.
   </td>
   <td>Performance: Running a large number of tests can be slow, especially for widget and integration tests.
   </td>
  </tr>
  <tr>
   <td>Hot Reload: Supports Flutter’s hot reload feature, making it faster to see the impact of code changes during testing.
   </td>
   <td>Limited to Flutter: Only applicable to Flutter applications, limiting its use for testing non-Flutter codebases.
   </td>
  </tr>
  <tr>
   <td>Detailed Documentation: Extensive documentation and community support are available, making it easier to get started.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Automated Testing: This can be integrated into CI/CD pipelines for automated testing.
   </td>
   <td>
   </td>
  </tr>
</table>



### Flutter Driver

Flutter Driver is a testing framework for Flutter apps that allows for end-to-end (E2E) testing. It enables developers to simulate user interactions and verify that the application behaves as expected.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>End-to-End Testing: Enables comprehensive E2E testing to simulate real user interactions.
   </td>
   <td>Setup Complexity: Requires additional setup compared to unit and widget tests.
   </td>
  </tr>
  <tr>
   <td>Detailed Assertions: Allows for detailed verification of app state and UI elements.
   </td>
   <td>Performance: E2E tests can be time-consuming to run, especially for large applications.
   </td>
  </tr>
  <tr>
   <td>Integration with CI/CD: This can be integrated into CI/CD pipelines to automate E2E testing.
   </td>
   <td>Maintenance: E2E tests can be brittle and require regular maintenance to keep up with UI changes.
   </td>
  </tr>
  <tr>
   <td>Cross-Platform: Tests can be run on both Android and iOS devices, ensuring consistency across platforms.
   </td>
   <td>
   </td>
  </tr>
</table>



### Selenium

Selenium is a widely used open-source framework for automating web browsers. It is used primarily for testing web applications, providing a suite of tools to create robust and browser-based automation suites and tests.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Cross-Browser Testing: Supports multiple browsers (Chrome, Firefox, Safari, etc.), ensuring wide coverage.
   </td>
   <td>Not Specific to Flutter: Primarily designed for web applications, not directly suitable for mobile or Flutter apps.
   </td>
  </tr>
  <tr>
   <td>Language Support: Supports multiple programming languages (Java, Python, C#, etc.).
   </td>
   <td>Setup and Maintenance: Requires significant setup and ongoing maintenance, particularly for complex test cases.
   </td>
  </tr>
  <tr>
   <td>Integration: This can be integrated with various CI/CD tools and test frameworks.
   </td>
   <td>Performance: Tests can be slow, especially when dealing with complex web applications and browser interactions.
   </td>
  </tr>
  <tr>
   <td>Large Community: Extensive community support and a rich ecosystem of plugins and tools.
   </td>
   <td>
   </td>
  </tr>
</table>



### Appium

Appium is an open-source tool for automating mobile applications. It allows for the automation of native, hybrid, and mobile web applications on both iOS and Android platforms.



<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Cross-Platform: Supports both Android and iOS, allowing for comprehensive mobile app testing.
   </td>
   <td>Complex Setup: Requires significant setup and configuration, especially for running tests on both platforms.
   </td>
  </tr>
  <tr>
   <td>Language Flexibility: Tests can be written in various programming languages (Java, Python, JavaScript, etc.).
   </td>
   <td>Performance: Tests can be slow, particularly when dealing with complex UI interactions.
   </td>
  </tr>
  <tr>
   <td>Wide Framework Support: Integrates with various testing frameworks and tools.
   </td>
   <td>Maintenance: E2E tests can be brittle and require regular updates to remain effective.
   </td>
  </tr>
  <tr>
   <td>Community and Resources: Strong community support with extensive resources and documentation.
   </td>
   <td>
   </td>
  </tr>
</table>



### Detox

Detox is an end-to-end testing library for React Native applications. It is designed to be fast and reliable, allowing for testing of user interactions and ensuring the app behaves as expected.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Fast and Reliable: Designed for fast and reliable E2E testing, with synchronization features to ensure tests only proceed when the app is idle.
   </td>
   <td>Specific to React Native: Primarily designed for React Native apps, not suitable for Flutter or other frameworks.
   </td>
  </tr>
  <tr>
   <td>Automation: Easily integrates into CI/CD pipelines for automated testing.
   </td>
   <td>Setup Complexity: Requires setup and configuration, which can be complex for new users.
   </td>
  </tr>
  <tr>
   <td>Cross-Platform: Supports both iOS and Android, ensuring consistency across platforms.
   </td>
   <td>Learning Curve: Developers need to learn Detox-specific syntax and practices.
   </td>
  </tr>
  <tr>
   <td>Detailed Assertions: Provides detailed assertions for verifying UI states and interactions.
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for Architectural Requirements


##### Flutter's Built-in Test Suite

The built-in test suite provides a comprehensive and integrated solution for unit, widget, and integration testing of Flutter applications. It is ideal for maintaining code quality and ensuring reliable app performance.


##### Flutter Driver

Flutter Driver enables detailed end-to-end testing, simulating user interactions to verify the overall behaviour of Flutter applications. It is well-suited for comprehensive testing across multiple platforms.


##### Selenium

While Selenium is a powerful tool for web application testing, it is not directly applicable to Flutter apps. However, it is beneficial for testing web components or backend services that interact with Flutter apps.


##### Appium

Appium offers robust cross-platform mobile testing capabilities, making it a suitable alternative for testing Flutter apps on both Android and iOS. It provides flexibility in test automation and integration.


##### Detox

Detox is optimized for React Native applications, providing fast and reliable E2E testing. It is not directly applicable to Flutter, but it offers valuable insights into testing practices for mobile applications.


## External API


### RAWG API


#### What is RAWG API

The RAWG API is a video game database API that provides access to a comprehensive collection of video game data, including details about games, developers, publishers, and platforms. It offers endpoints for searching, retrieving game details, and accessing related media such as screenshots and videos.


#### Pros and cons


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Extensive Database: Provides a vast amount of data on a wide range of video games, including historical and newly released titles.
   </td>
   <td>Rate Limits: The free tier has rate limits that might be restrictive for high-traffic applications.
   </td>
  </tr>
  <tr>
   <td>Rich Media Content: Offers access to game media such as screenshots, videos, and user reviews.
   </td>
   <td>Dependency: Reliance on an external API can lead to issues if the service experiences downtime or changes.
   </td>
  </tr>
  <tr>
   <td>Detailed Information: Includes comprehensive details about games, developers, publishers, genres, and platforms.
   </td>
   <td>Limited Customization: The API provides data as-is, with limited options for customization or filtering.
   </td>
  </tr>
  <tr>
   <td>Free Tier: Offers a free tier with generous limits, suitable for many applications.
   </td>
   <td>Usage Restrictions: Terms of use and potential restrictions on commercial usage.
   </td>
  </tr>
  <tr>
   <td>Active Development: Regular updates and additions to the database ensure up-to-date information.
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for architectural requirements

The RAWG API provides a robust solution for accessing video game data, supporting applications that require comprehensive and up-to-date game information. It is particularly useful for gaming-related apps or services that need rich media content and detailed game data.


### IGDB API


##### What is IGDB API

The IGDB (Internet Games Database) API is another comprehensive video game database API. It offers detailed information about video games, including metadata, release dates, reviews, and media content.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Comprehensive Data: Provides detailed information on a wide range of video games.
   </td>
   <td>Rate Limits: Similar to RAWG, the free tier has rate limits that may be restrictive for high-traffic applications.
   </td>
  </tr>
  <tr>
   <td>Rich Media: Offers access to images, videos, and other media content related to games.
   </td>
   <td>API Changes: Changes to the API can affect the application, requiring ongoing maintenance.
   </td>
  </tr>
  <tr>
   <td>Detailed Metadata: Includes extensive metadata about games, developers, publishers, genres, and platforms.
   </td>
   <td>Dependency: Reliance on an external service can lead to issues if the API experiences downtime.
   </td>
  </tr>
  <tr>
   <td>Search and Filtering: Allows for advanced search and filtering options to retrieve specific data.
   </td>
   <td>Cost: Advanced features and higher usage may require a paid plan.
   </td>
  </tr>
  <tr>
   <td>Community Contributions: Data is often updated and contributed by the gaming community.
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for Architectural Requirements

The IGDB API is well-suited for applications needing comprehensive video game data and media content. It supports detailed searches and filtering, making it ideal for gaming apps that require specific and extensive game information.


### Own API


#### What is it

Creating its API involves developing a custom API tailored to the specific needs of the application. This API can be built to handle any type of data and functionality required, providing complete control over the design, implementation, and maintenance.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Customization: Complete control over the API design, allowing for tailored solutions that meet specific requirements.
   </td>
   <td>Development Time: Requires significant time and resources to develop and maintain.
   </td>
  </tr>
  <tr>
   <td>No Rate Limits: No dependency on external rate limits, ensuring consistent performance for high-traffic applications.
   </td>
   <td>Maintenance: Ongoing maintenance and updates are necessary to ensure reliability and performance.
   </td>
  </tr>
  <tr>
   <td>Flexibility: Ability to add or modify features and endpoints as needed.
   </td>
   <td>Infrastructure: Requires infrastructure setup and management, including hosting, scaling, and monitoring.
   </td>
  </tr>
  <tr>
   <td>Security: Greater control over security measures and data privacy.
   </td>
   <td>Expertise: Needs in-house expertise in API development, security, and maintenance
   </td>
  </tr>
</table>



#### Support for Architectural Requirements

Creating an API provides maximum flexibility and control, making it ideal for applications with specific requirements that cannot be met by external APIs. It ensures complete ownership of the data and functionality, with the ability to scale and adapt as needed.


## Database


### Firestore

Firestore is a NoSQL, document-oriented database developed by Google, which is part of the Firebase platform. It provides real-time synchronization, scalability, and a flexible data model, making it suitable for a wide range of applications, especially those requiring real-time updates.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Real-time synchronization: Firestore automatically synchronizes data across all connected clients in real time.
   </td>
   <td>NoSQL limitations: Firestore's NoSQL nature might not be suitable for applications requiring complex relational queries.
   </td>
  </tr>
  <tr>
   <td>Scalability: Firestore is designed to scale automatically with your application.
   </td>
   <td>Pricing: Firestore can become expensive with high data volumes and operations.
   </td>
  </tr>
  <tr>
   <td>Flexible data model: Being a NoSQL database, Firestore allows for flexible, hierarchical data structures.
   </td>
   <td>Learning curve: Developers used to SQL databases might find Firestore's query language and data modelling differently.
   </td>
  </tr>
  <tr>
   <td>Integration with Firebase: Firestore integrates seamlessly with other Firebase services, making it easy to build full-stack applications.
   </td>
   <td>Vendor lock-in: Heavily relying on Firestore means being tied to Google's ecosystem.
   </td>
  </tr>
  <tr>
   <td>Strong security: Firestore offers robust security features, including rules-based access control and integrated authentication.
   </td>
   <td>
   </td>
  </tr>
</table>



### MongoDB

MongoDB is a popular open-source NoSQL database known for its flexibility, scalability, and ease of use. It stores data in a JSON-like format, allowing for dynamic schemas and making it a suitable choice for a wide range of applications, particularly those requiring large-scale data storage and real-time analytics.


<table>
  <tr>
   <td>Pros
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>Flexible schema: MongoDB's JSON-like document structure allows for dynamic and flexible schemas.
   </td>
   <td>Memory usage: MongoDB can consume a significant amount of memory for indexes and data.
   </td>
  </tr>
  <tr>
   <td>Scalability: Designed for horizontal scalability, MongoDB can handle large amounts of data across distributed systems.
   </td>
   <td>Complexity in transactions: While MongoDB supports ACID transactions, they can be more complex to implement compared to traditional SQL databases.
   </td>
  </tr>
  <tr>
   <td>Ease of use: The document model is intuitive for developers, and MongoDB provides a rich query language.
   </td>
   <td>Data redundancy: Denormalization in MongoDB can lead to data redundancy and increased storage requirements.
   </td>
  </tr>
  <tr>
   <td>Rich ecosystem: MongoDB has a strong ecosystem with tools for monitoring, backup, and automation.
   </td>
   <td>Performance: For some use cases, MongoDB might not perform as well as specialized databases.
   </td>
  </tr>
</table>



### PostgreSQL


#### What is PostgreSQL

PostgreSQL or Postgres is a powerful and open-source object-relational system (RDMS) that emphasizes extensibility and SQL compliance.  Postgres features database transactions and queries that are atomic, consistent and isolated.  It has been used for over 35 years by many systems.


#### Pros and cons


<table>
  <tr>
   <td>Pros 
   </td>
   <td>Cons
   </td>
  </tr>
  <tr>
   <td>PostgreSQL is an open-source project, which means that a large community is available that caters to specific development needs without the involvement of a corporate party.
   </td>
   <td>Complexity: With its extensive feature set, PostgreSQL can be complex to configure and optimize.
   </td>
  </tr>
  <tr>
   <td>Supabase is built on a PostgreSQL database system, so these two technologies will seamlessly integrate.
   </td>
   <td>Performance tuning: Requires careful tuning for optimal performance, especially for large-scale applications.
   </td>
  </tr>
  <tr>
   <td>Open-source: PostgreSQL is an open-source project with a large, active community that provides extensive support and continuous improvements.
   </td>
   <td>Resource usage: PostgreSQL can be resource-intensive, requiring more memory and CPU compared to some other databases.
   </td>
  </tr>
  <tr>
   <td>Extensibility: PostgreSQL is highly extensible, supporting custom data types, functions, and operators.
   </td>
   <td>Learning curve: The richness of features can present a learning curve for new developers
   </td>
  </tr>
  <tr>
   <td>SQL compliance: PostgreSQL adheres to SQL standards, making it reliable for complex queries and transactions.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Advanced features: Includes support for advanced data types (JSON, XML, etc.), full-text search, and indexing techniques.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>Reliability: PostgreSQL is known for its reliability, data integrity, and fault tolerance.
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td>
   </td>
  </tr>
</table>



#### Support for Architectural Requirements


##### Firestore

Firestore provides strong support for real-time synchronization and scalability, making it ideal for applications requiring dynamic data updates. Its integration with Firebase simplifies development for mobile and web applications.


##### MongoDB

MongoDB offers a flexible and scalable solution, particularly well-suited for applications needing large-scale data storage and real-time analytics. Its document-oriented nature supports dynamic and complex data models.


##### PostgreSQL

PostgreSQL excels in supporting complex queries and transactions, with a robust feature set that includes advanced data types and indexing techniques. Its SQL compliance and extensibility make it a reliable choice for a wide range of applications.