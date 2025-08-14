****AuthPage: The Application's Gatekeeper****

The AuthPage is the central hub of our application's user flow. Its primary purpose is to act as a smart gatekeeper, directing users to the correct screen based on their current authentication and profile status.

This page uses a StreamBuilder to listen for real-time changes from Firebase, ensuring that the app always shows the right screen as the user's status changes (e.g., after they log in or update their profile).

How It Works
The page's logic is built on two nested StreamBuilder widgets that continuously monitor the user's state.

Authentication Check (Outer Stream) 🔐

The first StreamBuilder listens to FirebaseAuth.instance.authStateChanges(). This is the most crucial part, as it tells us immediately if a user is logged in or not.

If the stream reports that a user is not logged in, the app shows the LoginOrRegisterPage.

If the stream reports that a user is logged in, the app proceeds to the next check.

User Data Check (Inner Stream) 📝

The second StreamBuilder listens to the user's document in Firebase Firestore. This allows the app to check for critical profile information in real-time.

Specifically, it checks two boolean fields:

termsAccepted: Has the user accepted the terms and conditions?

profileComplete: Has the user finished filling out their profile information?

The Redirection Logic
Based on the checks above, the AuthPage routes the user to the appropriate screen:

Case 1: User is NOT logged in

Destination: LoginOrRegisterPage

Reason: The user needs to sign up or log in.

Case 2: User IS logged in, and profile is complete

Condition: termsAccepted == true AND profileComplete == true

Destination: HomePage

Reason: The user is authenticated and has a complete profile, so they are ready to use the app.

Case 3: User IS logged in, but terms are NOT accepted

Condition: termsAccepted is false or the user's data does not exist in Firestore yet.

Destination: TermsAndPrivacyPage

Reason: The user must accept the terms before proceeding.

Case 4: User IS logged in, terms are accepted, but profile is NOT complete

Condition: termsAccepted == true AND profileComplete == false

Destination: UserInfoPage

Reason: The user must complete their profile before accessing the main features of the app.

In summary, the AuthPage is a non-visible but essential part of the user experience. It ensures that every user is directed to the exact page they need to be on, providing a secure and logical flow from the moment the app is launched.