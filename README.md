# 🌸 Flowrist – Flower Delivery App

<p align="center">
  <img src="https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151100.png" width="180" alt="Flowrist Forgot Password Screen"/>
</p>

<h3 align="center">A Modern Flower Delivery Experience Built with Flutter 💐</h3>

<p align="center">
  A cross-platform flower delivery application that makes discovering, selecting, and ordering flowers simple and convenient.
</p>

<p align="center">
  <b>Built with Flutter • Dart • BLoC • Clean Architecture</b>
</p>

---

## 📱 App Screenshots

Explore the Flowrist application through the following screenshots:

<table>
  <tr>
    <td align="center">
      <b>Forgot Password</b><br/>
      <img src="https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151100.png" width="220" alt="Forgot Password Screen"/>
    </td>
    <td align="center">
      <b>Login</b><br/>
      <img src="https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151526.png" width="220" alt="Login Screen"/>
    </td>
    <td align="center">
      <b>Home</b><br/>
      <img src="https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151602.png" width="220" alt="Home Screen"/>
    </td>
  </tr>
  <tr>
    <td align="center">
      <b>Profile</b><br/>
      <img src="https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151624.png" width="220" alt="Profile Screen"/>
    </td>
    <td align="center">
      <b>Order Tracking</b><br/>
      <img src="https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151639.png" width="220" alt="Order Tracking Screen"/>
    </td>
    <td align="center">
      <b>Checkout</b><br/>
      <img src="https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151711.png" width="220" alt="Checkout Screen"/>
    </td>
  </tr>
</table>

---

## 📖 About The Project

**Flowrist** is a cross-platform flower delivery mobile application developed using Flutter and Dart.

It provides customers with a convenient shopping experience where they can explore flower collections, browse categories, view products, manage their shopping carts, and place orders.

The project focuses on scalable architecture, clean code principles, efficient state management, REST API integration, and location-based services.

## ✨ Features

- 🏠 **Home:** Browse featured products and flower collections.
- 🌺 **Categories:** Explore flowers through different categories.
- 🛍️ **Product Browsing:** Discover available flowers and product details.
- 🛒 **Shopping Cart:** Manage selected products and cart items.
- 👤 **Profile:** Access and manage user profile information.
- 🔐 **Authentication:** User authentication and secure token management.
- 🌍 **Maps Integration:** Interactive maps powered by OpenStreetMap.
- 📍 **Location Services:** Location-based functionality for delivery.
- 🚚 **Driver Tracking:** Companion driver tracking application for delivery workflows.
- 🔔 **Push Notifications:** Firebase Cloud Messaging integration.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Framework | Flutter |
| Programming Language | Dart |
| State Management | BLoC / Cubit |
| Architecture | Clean Architecture |
| Design Principles | SOLID Principles |
| Design Pattern | Repository Pattern |
| Dependency Injection | GetIt, Injectable |
| Networking | Dio, Retrofit |
| Navigation | GoRouter |
| Maps | Flutter Map |
| Map Provider | OpenStreetMap |
| Routing Engine | OSRM |
| Notifications | Firebase Cloud Messaging |
| Secure Storage | Flutter Secure Storage |
| Serialization | json_serializable |
| Code Generation | build_runner |
| Version Control | Git & GitHub |

## 🏗️ Project Architecture

Flowrist follows **Clean Architecture** to maintain separation of concerns, improve testability, and make the application easier to maintain and extend.

The codebase is organized into three main layers:

### 1. Presentation Layer
Responsible for the user interface and application interaction.

- Screens and reusable widgets.
- Cubits and states.
- UI state management.
- User interaction handling.

### 2. Domain Layer
Contains the core business logic of the application.

- Entities.
- Use cases.
- Repository contracts.

### 3. Data Layer
Responsible for data management and communication with external services.

- Data sources.
- API services.
- Data models.
- Repository implementations.
- JSON serialization.

## 🔌 Backend Integration

The application communicates with backend services through RESTful APIs.

Key technologies and practices include:

- Dio for HTTP requests.
- Retrofit for API service generation.
- JSON serialization and deserialization.
- Repository Pattern for data handling.
- Authentication and secure token management.
- Centralized network configuration and error handling.

## 🗺️ Maps & Location Services

Flowrist integrates location-based services to support delivery-related functionality.

- **Flutter Map:** Interactive map rendering.
- **OpenStreetMap:** Map data provider.
- **OSRM:** Route calculation and routing support.

## 🚚 Driver Tracking Application

Flowrist is supported by a companion Driver Tracking App designed to work alongside the flower delivery application.

The companion application supports delivery-related workflows and location tracking, connecting the customer ordering experience with the delivery process.

## 🔔 Push Notifications

Firebase Cloud Messaging (FCM) is integrated to support push notifications and keep users informed about relevant application updates.

## 💉 Dependency Injection

GetIt and Injectable are used to manage dependencies and provide a scalable dependency injection setup.

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Flutter SDK
- Dart SDK
- Android Studio or Visual Studio Code
- Git

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Flutter-Team-4-Elevate/flowrist.git
```

**2. Navigate to the project directory**

```bash
cd flowrist
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Generate required files**

```bash
dart run build_runner build --delete-conflicting-outputs
```

**5. Run the application**

```bash
flutter run
```

## 👨‍💻 My Contributions

As a Flutter Developer, my contributions included:

- Developing responsive and reusable Flutter UI components.
- Implementing application features using BLoC and Cubit.
- Applying Clean Architecture principles and SOLID concepts.
- Integrating REST APIs using Dio and Retrofit.
- Implementing dependency injection using GetIt and Injectable.
- Working with Flutter Map and OpenStreetMap.
- Integrating routing services using OSRM.
- Implementing secure local storage.
- Collaborating with team members using Git and GitHub.

## 👥 Team Members

- Ali Abdelwahab
- Haneen Ehdaa
- Mahmoud Ibrahim

## 📂 Project Structure

```text
lib/
├── config/
│   ├── di/
│   ├── routes/
│   └── theme/
│
├── core/
│   ├── api/
│   ├── base/
│   ├── constants/
│   ├── errors/
│   ├── storage/
│   └── utils/
│
├── features/
│   ├── auth/
│   ├── home/
│   ├── categories/
│   ├── products/
│   ├── cart/
│   ├── profile/
│   └── location/
│
└── main.dart
```

*Note: Adjust the structure above to match the actual repository folders.*

## 📌 Project Status

Developed as a collaborative Flutter team project.

---

<p align="center">
  <b>Made with ❤️ using Flutter & Dart</b>
</p>
