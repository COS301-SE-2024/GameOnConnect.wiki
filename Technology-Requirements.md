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

## Backend
### Firebase
> Firebase offers a suite of cloud-based services, including real-time databases, authentication, hosting, and more. It provides scalability, reliability, and seamless integration with Flutter for a full-stack development experience.

## API's
### RAWG API
> The project will utilize the free tier of the RAWG Video Games Database API for accessing video game data as suggested in the specification. This API offers a comprehensive database of video games (350 000 games), including metadata, making it ideal for gaming-related applications.

## Database
### Cloud Firestore
> Cloud Firestore, a part of the Firebase suite, will be used as the database. Cloud Firestore is a flexible, scalable NoSQL database that seamlessly integrates with Firebase and offers real-time data synchronization across clients.

## Testing
### Flutter Driver
> Testing will be conducted using Patrol for integration testing, Flutter Test Package for unit testing and the Flutter Driver for mobile app functionality testing. Patrol provides a robust testing environment for Flutter apps across different devices and configurations.

## Security
### JWT Tokens
> Security measures include the use of JWT tokens and OAuth 2.0 for authentication provided by Firebase, ensuring secure access to the application's resources. These industry-standard protocols help mitigate security risks and protect user data.