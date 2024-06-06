# Coding Standards Document
## Table of Contents

1. [Introduction](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#1-introduction)

2. [General Guidelines](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#2-general-guidelines)

3. [Naming Conventions](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#3-naming-conventions)

> 3.1 [Variables](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#31-variables)

> 3.2 [Functions](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#32-functions)

> 3.3 [Classes](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#33-classes)

> 3.4 [Constants](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#34-constants)

4. [Code Structure](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#4-code-structure)

> 4.1 [Indentation](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#41-indentation)

> 4.2 [Line Length](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#42-line-length)

> 4.3 [Spacing](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#43-spacing)

> 4.4 [Widget Structure](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#44-widget-structure)

5. [Commenting and Documentation](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#5-commenting-and-documentation)

> 5.1 [Inline Comments](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#51-inline-comments)

> 5.2 [Block Comments](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#52-block-comments)

> 5.3 [Documentation](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#53-documentation)

6. [State Management](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#6-state-management)

7. [Error Handling](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#7-error-handling)

8. [Firebase Best Practices](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#8-firebase-best-practices)

9. [Testing](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#9-testing)

10. [Version Control](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#10-version-control)

11. [Code Review](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#11-code-review)

12. [References](https://github.com/COS301-SE-2024/GameOnConnect/wiki/_new#12-references)

## 1. Introduction
This document provides coding standards and guidelines to ensure code quality, maintainability, and consistency for projects using Flutter and Firebase. Adhering to these standards will help in understanding and maintaining the codebase.

## 2. General Guidelines
Write clear, readable, and maintainable code.
Follow DRY (Don't Repeat Yourself) and KISS (Keep It Simple, Stupid) principles.
Adhere to the Flutter and Dart best practices and Firebase security rules.

## 3. Naming Conventions
### 3.1 Variables
Use meaningful and descriptive names.

Use camelCase for variable names.

    // Good
    int userAge;

    // Bad
    int ua;

### 3.2 Functions
Use descriptive names.

Use camelCase for function names.

    // Good
    void fetchUserData() { }

    // Bad
    void fetch() { }

### 3.3 Classes
Use PascalCase for class names.

    // Good
    class UserProfile { }

    // Bad
    class userprofile { }

### 3.4 Constants
Use UPPERCASE_WITH_UNDERSCORES for constant names.

    // Good
    const int MAX_USERS = 100;

    // Bad
    const int maxUsers = 100;

## 4. Code Structure
### 4.1 Indentation
Use 2 spaces per indentation level.

    void main() {
      if (true) {
        print("Indented");
      }
    }

### 4.2 Line Length
Limit lines to 80 characters. Use line breaks for longer lines.

    // Good
    final message = "This is a long message "
                    "that is split into multiple lines.";

    // Bad
    final message = "This is a very long message that exceeds the limit of 80 characters.";

### 4.3 Spacing
Use spaces around operators and after commas.

    // Good
    int result = a + b;

    // Bad
    int result=a+b;

### 4.4 Widget Structure
Structure widgets hierarchically for readability.

Use const constructors where possible to optimize performance.

    // Good
    Widget build(BuildContext context) {
      return const Scaffold(
        body: Center(
          child: Text("Hello, World!"),
        ),
      );
    }

    // Bad
    Widget build(BuildContext context) {
      return Scaffold(body: Center(child: Text("Hello, World!")));
    }

## 5. Commenting and Documentation
### 5.1 Inline Comments
Use inline comments sparingly and only for complex or non-obvious code.

    int result = calculate();  // Calculate the final result

### 5.2 Block Comments
Use block comments to explain sections of code.

    /*
     * This block of code fetches user data
     * and handles authentication.
     */

### 5.3 Documentation
Write Dartdoc comments for public classes and functions.

    /// Adds two numbers and returns the result.
    /// 
    /// The parameters [a] and [b] are the numbers to be added.
    int add(int a, int b) {
      return a + b;
    }

## 6. State Management
Use appropriate state management techniques based on the complexity of the app (e.g., Provider, Riverpod, Bloc, etc.).

Keep business logic separate from UI code.

    // Example using Provider
    class CounterModel extends ChangeNotifier {
      int _counter = 0;
      int get counter => _counter;
      void increment() {
        _counter++;
        notifyListeners();
      }
    }

## 7. Error Handling
Use try-catch blocks to handle exceptions gracefully.

Avoid using exceptions for control flow.

    // Good
    try {
      final user = await fetchUser();
    } catch (e) {
      print('Error fetching user: $e');
    }

    // Bad
    if (errorOccurred) {
      throw Exception("Error occurred");
    }

## 8. Firebase Best Practices
Secure Firestore rules and Firebase functions.

Use Firestore transactions where data consistency is crucial.

Handle asynchronous operations correctly.

    // Good Firestore query
    FirebaseFirestore.instance
        .collection('users')
        .where('isActive', isEqualTo: true)
        .get()
        .then((snapshot) {
          // Handle snapshot
        }).catchError((error) {
          // Handle error
        });

## 9. Testing
Write unit tests for business logic.

Use widget tests for UI components.

Follow TDD (Test-Driven Development) principles when possible.

    void main() {
      test('Counter increments', () {
        final counter = CounterModel();
        counter.increment();
        expect(counter.counter, 1);
      }); 
    }

### 10. Version Control
Commit code regularly with meaningful commit messages.

Use branching strategies for feature development, bug fixes, and releases.

    // Good commit message
    git commit -m "Implement user authentication with Firebase"

    // Bad commit message
    git commit -m "Fix"

## 11. Code Review
Conduct regular code reviews.
Provide constructive feedback and focus on the code, not the person.

## 12. References
Effective Dart
Flutter Documentation
Firebase Documentation