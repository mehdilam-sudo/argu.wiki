# `main.dart`

This file is the main entry point for the Flutter application. It's responsible for initializing core services and determining the first screen a user sees upon launching the app.

## Key Features

-   **Service Initialization**: This file handles the asynchronous initialization of **Firebase** for backend services and **`SharedPreferences`** for local data storage.
-   **Onboarding Logic**: It checks for a flag in local storage to determine if the user has completed the onboarding process.
-   **Dynamic Navigation**: Based on the onboarding status, the app navigates the user to the correct initial page (`OnboardingPage` or `AuthPage`).
-   **Theme Management**: It sets up both light and dark themes for the entire application, respecting the user's system preferences.

---

## Code Breakdown

```dart
// Imports
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:argu/firebase_options.dart';
import 'package:argu/pages/onboarding_page.dart';
import 'package:argu/pages/auth_page.dart';
import 'package:argu/theme/theme.dart';

// The main entry point of the app
void main() async {
  // Ensure that all Flutter widgets are initialized before any other operations.
  WidgetsFlutterBinding.ensureInitialized();
  
  // Initialize Firebase with the platform-specific options.
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );

  // Get an instance of SharedPreferences for accessing local device storage.
  final sharedPreferences = await SharedPreferences.getInstance();
  
  // Check for the 'seenOnboarding' flag. The '?? false' provides a default
  // value for new users, ensuring they see the onboarding flow.
  final bool seenOnboarding = sharedPreferences.getBool('seenOnboarding') ?? false;

  // Launch the app, passing the onboarding status to the root widget.
  runApp(MyApp(seenOnboarding: seenOnboarding));
}

// The root widget of the application
class MyApp extends StatelessWidget {
  final bool seenOnboarding;

  const MyApp({super.key, required this.seenOnboarding});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false, // Hides the red "DEBUG" banner.
      
      // The home screen is determined by the 'seenOnboarding' value.
      // If 'true', it goes to AuthPage. If 'false', it goes to OnboardingPage.
      home: seenOnboarding ? const AuthPage() : const OnboardingPage(),
      
      // Set the app's themes. The dark theme is used if the user's system
      // is set to dark mode.
      theme: lightMode,
      darkTheme: darkMode,
    );
  }
}
```

### Detailed Explanation

#### The `main()` Function
The `main()` function is the first code to execute. It's marked as `async` because it needs to perform operations that take time, such as initializing Firebase.

1.  `WidgetsFlutterBinding.ensureInitialized()`: This is a crucial command that ensures the Flutter framework's engine is fully ready before any other calls are made to plugins.
2.  `Firebase.initializeApp()`: This line initializes the **Firebase** services for your application.
3.  `SharedPreferences` Check:
    -   `final sharedPreferences = await SharedPreferences.getInstance();`: This gets the singleton instance of the `SharedPreferences` object.
    -   `final bool seenOnboarding = sharedPreferences.getBool('seenOnboarding') ?? false;`: This line checks for a boolean value under the key `'seenOnboarding'`. The `?? false` is an essential null-aware operator. It ensures that new users always see the onboarding screen.
4.  `runApp()`: This function starts the Flutter application by building the `MyApp` widget.

#### The `MyApp` Widget
`MyApp` is the root widget of the application.

-   `MaterialApp`: This widget provides the basic structure for a Material Design application.
    -   `home: seenOnboarding ? const AuthPage() : const OnboardingPage()`: This is the core logic for the initial page. If `true`, it loads the `AuthPage`; if `false`, it loads the `OnboardingPage`.
    -   `theme: lightMode` and `darkTheme: darkMode`: These properties apply the custom light and dark themes.