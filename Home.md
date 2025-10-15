# Tech Stack and Architecture: La Mano Conquian

This document outlines the technology stack and architecture for **La Mano: Conquian**, a cross-platform mobile application for the card game Conquian. The architecture is specifically designed to support both offline (vs. AI) and online (player vs. player) gameplay from a single, maintainable codebase.

## Guiding Philosophy

The core principle of our architecture is the **separation of concerns**. The game's rules and logic are completely decoupled from the user interface and backend services. This allows us to build a fully functional offline game first and then "layer" on the online functionality, ensuring that the game rules remain consistent and easily testable across all modes.

---

## Core Components

The application is composed of three primary layers: the Client (UI), the Backend (Services), and a shared Core (Game Logic).

### 1. Client-Side Framework: Flutter

The user-facing mobile application for both iOS and Android is built using Flutter.

* **What it is:** Flutter is Google's UI toolkit for building beautiful, natively compiled applications for mobile, web, and desktop from a single codebase.
* **Language:** Dart
* **Why we chose it:**
    * **Cross-Platform:** A single codebase supports both Android and iOS, drastically reducing development and maintenance time.
    * **High Performance:** Flutter compiles to native ARM machine code, ensuring smooth animations and a responsive user experience critical for a card game.
    * **Expressive UI:** It provides complete control over the UI, allowing for the creation of a rich, custom-styled game interface.

### 2. Backend Services: Firebase

For online functionality, we leverage Firebase, Google's Backend-as-a-Service (BaaS) platform.

* **What it is:** A suite of cloud-based tools that handle server-side needs like databases, authentication, and serverless functions.
* **Why we chose it:**
    * **Seamless Flutter Integration:** The FlutterFire library provides best-in-class integration, making development fast and reliable.
    * **Real-time Capabilities:** Essential for a multiplayer game.
    * **Scalability:** Built on Google's infrastructure, it scales automatically from zero to millions of users.
* **Specific Services Used:**
    * **Firebase Authentication:** Manages all user sign-up and login functionality (e.g., email/password, Google Sign-In).
    * **Cloud Firestore:** A NoSQL real-time database used to store and synchronize game state (player hands, the deck, turns) between players in an online match.
    * **Cloud Functions:** Serverless functions that host the authoritative game logic. This prevents cheating, as all moves in an online game are validated on the server, not on the client's device.

### 3. Core Game Logic: Pure Dart Engine

This is the "brain" of the application. It contains all the rules and state management for a game of Conquian.

* **What it is:** A self-contained library written in pure Dart, with **zero dependencies on Flutter or Firebase**.
* **Why it's separate:**
    * **Reusability:** The exact same game logic code is used by the mobile app for offline play and by Cloud Functions for online play. This follows the DRY (Don't Repeat Yourself) principle.
    * **Testability:** The game logic can be unit-tested thoroughly without needing to run a mobile simulator or connect to a database.
    * **Offline-First:** Enables the development of a complete, playable offline game against an AI before any backend infrastructure is introduced.
* **Components:**
    * **Data Models:** `Card`, `Deck`, `Player`, `GameState`.
    * **Rule Engine:** Functions to validate moves, check for winning conditions, and manage game flow.
    * **AI Player:** Logic for an AI opponent that can analyze the game state and make decisions.

---

## Architectural Flow

The separation of logic allows for two distinct operational flows:

### Offline Mode (Player vs. AI)

The entire game loop runs locally on the user's device.