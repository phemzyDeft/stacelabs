# Task Tracker Mobile App

A clean, modern mobile application built with React Native and Expo for managing daily tasks.

## Table of Contents
- [Setup Instructions](#setup-instructions)
- [Libraries Used](#libraries-used)
- [Future Improvements](#future-improvements)

## Setup Instructions

### Prerequisites
- Node.js (version 18 or above recommended)
- React Native / Expo environment setup locally, or the **Expo Go** app installed on your physical device.

### Installation

1. **Clone or Download** the project repository.
2. **Navigate** to the project directory:
   ```bash
   cd stacelabs
   ```
3. **Install dependencies**:
   ```bash
   npm install
   ```
4. **Start the development server**:
   ```bash
   npx expo start
   ```
5. **Run the App**:
   - Press `i` to open in an iOS Simulator.
   - Press `a` to open in an Android Emulator.
   - Or, scan the QR code in the terminal using the **Expo Go** app on your physical device.

## Libraries Used

I kept the dependencies minimal and relied on native or Expo-maintained libraries where possible to ensure robust performance and compatibility.

- **`expo-router`**: Chose this for modern, file-based routing to keep navigation simple and scalable, similar to Next.js in the web ecosystem.
- **`@react-native-async-storage/async-storage`**: Used for reliable, unencrypted local data persistence. It allows tasks to safely remain stored across app restarts without needing a complex database setup.
- **`expo-checkbox`**: Provides a standard, accessible, and cross-platform native checkbox component for toggling task completion.
- **`@expo/vector-icons` (Ionicons)**: Used for adding high-quality vector icons (like the add and trash icons) without bloating the app bundled size with custom image assets.

## Future Improvements

If given more time, I would focus on the following enhancements to scale the app and improve the user experience:

1. **Advanced State Management**: As the application grows, moving from local `useState` to a global state manager like **Zustand** or **Redux Toolkit** would make state updates cleaner و easier to test.
2. **Fluid Animations**: Implement **`react-native-reanimated`** to add sleek layout transitions when tasks are created, deleted, or filtered.
3. **Drag and Drop Sorting**: Allow users to manually reorder their tasks based on priority.
4. **Testing Suite**: Introduce comprehensive unit tests using **Jest** and **React Native Testing Library**, along with end-to-end tests via **Detox** to ensure critical paths (like data persistence) are resilient.
5. **Backend Synchronization**: Add an optional cloud sync feature using a backend service (e.g., Firebase, Supabase, or a custom Node.js API) to sync tasks across multiple devices.
