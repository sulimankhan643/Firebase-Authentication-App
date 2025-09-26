# Firebase Authentication App

This project is a simple Flutter application that demonstrates 
how to use **Firebase Authentication** with **Firestore** 
to manage user signup, login, and profile screens.

## Features
* **Signup Screen → Allows new users to create an account with email and password. User details are also stored in Firestore.
* **Login Screen → Existing users can log in with their email and password.
* **Profile Screen → After login, the app navigates to the profile page where user details are displayed.
* **Firebase Integration → Uses `firebase_core`, `firebase_auth`, and `cloud_firestore` for authentication and database storage.

## Project Structure

* `main.dart` → Entry point of the app. Initializes Firebase and sets up routes.
* `login_screen.dart` → Handles user login functionality.
* `signup_screen.dart` → Handles user signup functionality.
* `profile_screen.dart` → Displays logged-in user details.
* `firebase_options.dart` → Auto-generated file containing Firebase project configuration.
* `services.dart` → Contains Firebase authentication service functions.

## Requirements

1. Flutter SDK installed
2. Firebase project created and configured
3. Add the `google-services.json` file (for Android) and configure Firebase for iOS if needed

## Packages Used

* `firebase_core`
* `firebase_auth`
* `cloud_firestore`

## How to Run

1. Clone the project.
2. Run `flutter pub get` to install dependencies.
3. Add `google-services.json` in the `android/app` folder.
4. Run the app with:

   flutter run

## Screenshots
### Profile Screen
![Login Screen](pictures/s1.png)
![Profile Screen](pictures/s2.png)
## Notes
* Make sure your device/emulator has an active internet connection.
* If you see `[cloud_firestore/unavailable] client is offline`, 
* check your internet connection or Firebase setup.
