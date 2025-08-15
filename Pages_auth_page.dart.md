# auth_page.dart

This file contains the **AuthPage** widget, which acts as the central router for the application's user authentication flow. It listens for real-time changes in the user's sign-in state and profile data to navigate them to the correct screen.

## Key Features

* **Real-time Authentication State:** Uses `FirebaseAuth.instance.authStateChanges()` to listen for user sign-in and sign-out events. This ensures the app's UI is always synchronized with the user's authentication status.
* **Dynamic Profile Check:** Once a user is logged in, the widget subscribes to their Firestore profile document (`FirebaseFirestore.instance.collection('users').doc(user.uid).snapshots()`). This allows the app to react instantly to changes in the user's data.
* **Conditional Routing:** The widget implements a multi-stage routing logic to direct the user to one of four pages:
    * **LoginOrRegisterPage:** If the user is not authenticated.
    * **TermsAndPrivacyPage:** If the user is authenticated but their profile document doesn't exist or they haven't accepted the terms.
    * **UserInfoPage:** If the user has accepted the terms but hasn't completed their profile.
    * **HomePage:** If the user is authenticated, has accepted the terms, and has a complete profile.
* **Loading Indicators:** Displays a `CircularProgressIndicator` while waiting for authentication and profile data to load, providing a good user experience.

---

## Code Breakdown

```dart
// lib/pages/auth_page.dart
import 'package:firebase_auth/firebase_auth.dart';
import 'package:flutter/material.dart';
import 'home_page.dart';
import 'login_or_register_page.dart';
import 'terms_and_privacy_page.dart';
import 'user_info_page.dart';
import 'package:cloud_firestore/cloud_firestore.dart';

class AuthPage extends StatelessWidget {
  const AuthPage({super.key});

  @override
  Widget build(BuildContext context) {
    // This widget is a router, it should not return a Scaffold itself.
    // The pages it returns (HomePage, LoginOrRegisterPage, etc.) are responsible for their own Scaffolds.
    return StreamBuilder<User?>(
      // Listen to Firebase Authentication's 'authStateChanges()' stream.
      // This stream emits an event whenever the user's sign-in state changes.
      stream: FirebaseAuth.instance.authStateChanges(),
      builder: (context, snapshot) {
        // If we are waiting for authentication data, display a loading indicator.
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const Center(child: CircularProgressIndicator());
        }

        // If a user is not logged in, show the login or register page.
        final user = snapshot.data;
        if (user == null) {
          return const LoginOrRegisterPage();
        }

        // Listen to the user's profile document in Firestore.
        // This stream allows the app to react in real-time to profile changes.
        return StreamBuilder<DocumentSnapshot>(
          stream: FirebaseFirestore.instance.collection('users').doc(user.uid).snapshots(),
          builder: (context, userSnapshot) {
            // Display a loading indicator while we wait for the profile data.
            if (userSnapshot.connectionState == ConnectionState.waiting) {
              return const Center(child: CircularProgressIndicator());
            }

            // If the user's profile data doesn't exist, show the terms page.
            if (!userSnapshot.hasData || !userSnapshot.data!.exists) {
              return const TermsAndPrivacyPage();
            }

            // If the profile data is available, check the conditions.
            final data = userSnapshot.data!.data() as Map<String, dynamic>?;
            final termsAccepted = data?['termsAccepted'] == true;
            final profileComplete = data?['profileComplete'] == true;

            // If terms are accepted and the profile is complete, show the home page.
            if (termsAccepted && profileComplete) {
              return const HomePage();
            }

            // If terms are accepted but the profile is not complete, show the info page.
            if (termsAccepted && !profileComplete) {
              return const UserInfoPage();
            }
            
            // If none of the above, show the terms and privacy page as a default.
            return const TermsAndPrivacyPage();
          },
        );
      },
    );
  }
}
```

### Detailed Explanation

The core of this widget's logic is the nested use of **StreamBuilder**. This widget is a powerful tool in Flutter for managing asynchronous data, like data from Firebase streams.

---

### Outer `StreamBuilder` (FirebaseAuth)

* `stream: FirebaseAuth.instance.authStateChanges()`: This stream provides a continuous flow of user authentication events. It immediately emits the current auth state and then sends a new event whenever a user signs in, signs out, or their state changes.
* `if (snapshot.connectionState == ConnectionState.waiting)`: While the app is connecting to Firebase Auth, it shows a loading spinner to indicate work is being done.
* `if (user == null)`: If the stream's snapshot contains no user data, it means the user is not logged in. The widget then returns the **LoginOrRegisterPage**.

---

### Inner `StreamBuilder` (Firestore)

* `stream: FirebaseFirestore.instance.collection('users').doc(user.uid).snapshots()`: This stream listens for real-time changes to the current user's document in the **users** collection in Firestore.
* `if (userSnapshot.connectionState == ConnectionState.waiting)`: A second loading spinner is shown while the app waits for the user's profile data to be fetched from Firestore.
* `if (!userSnapshot.hasData || !userSnapshot.data!.exists)`: If the user's document doesn't exist (e.g., they just registered), they are directed to the **TermsAndPrivacyPage**.
* **Conditional Logic**: The heart of the nested **StreamBuilder** is the series of `if` statements. It checks two key fields in the user's document: **termsAccepted** and **profileComplete**.
    * `if (termsAccepted && profileComplete)`: If both are true, the user is fully set up and can access the app's main content on the **HomePage**.
    * `if (termsAccepted && !profileComplete)`: If terms are accepted but the profile is not, the user is sent to the **UserInfoPage** to complete their setup.

The final `return const TermsAndPrivacyPage();` acts as a default fallback, ensuring the user is always presented with the terms and privacy page if any of the previous conditions are not met.