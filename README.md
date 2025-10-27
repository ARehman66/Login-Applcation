# Android Login Application

## Overview
This Android application demonstrates a basic multi-screen login flow using **Jetpack Compose**.
It includes user authentication with hardcoded credentials and navigation between multiple activities.

## Features
- **Welcome Screen:** Displays a modern gradient background with a “Login” button leading to the login page.
- **Login Screen:** Allows users to log in using hardcoded credentials.
  - Username: **rehman**
  - Password: **1234**
- **Register Screen:** Lets users input a username and password (UI only, no backend storage).
- **Forgot Password Screen:** Provides a button to move to password reset.
- **Reset Password Screen:** Allows users to enter a current and new password (UI only).
- **Home Screen:** Displays a welcome message after successful login.

## Navigation Flow
1. **Welcome Screen →** Tap **Login** → Opens **Login Screen**
2. **Login Screen →**
   - If credentials are correct → Navigates to **Home Screen**
   - If “Register” or “Forgot Password” is selected → Navigates to those screens
3. **Forgot Password Screen →** Tap **Reset Now** → Opens **Reset Password Screen**
4. **Register / Reset Password Screens →** Contain simple forms with modern UI
5. **Home Screen →** Displays a confirmation of successful login

## Technologies Used
- **Kotlin**
- **Jetpack Compose (Material 3)**
- **Android Studio**
- **Gradients, Rounded Buttons, and Modern UI Styling**

## Hardcoded Credentials
