# 🌸 Flowrist – Flower Delivery App
## 📱 App Screenshots

\<p align="center">   \<img src="[https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151100.png](https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151100.png)" width="300" alt="Forgot Password Screen"/> \</p> \<p align="center">\<b>Forgot Password\</b>\</p>

\<p align="center">   \<img src="[https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151526.png](https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151526.png)" width="300" alt="Login Screen"/> \</p> \<p align="center">\<b>Login Screen\</b>\</p>

\<p align="center">   \<img src="[https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151602.png](https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151602.png)" width="300" alt="Home Screen"/> \</p> \<p align="center">\<b>Home Screen\</b>\</p>

\<p align="center">   \<img src="[https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151624.png](https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151624.png)" width="300" alt="Profile Screen"/> \</p> \<p align="center">\<b>Profile Screen\</b>\</p>

\<p align="center">   \<img src="[https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151639.png](https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151639.png)" width="300" alt="Order Tracking Screen"/> \</p> \<p align="center">\<b>Order Tracking\</b>\</p>

\<p align="center">
&#x20; \<img src="[https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151711.png](https://raw.githubusercontent.com/Flutter-Team-4-Elevate/flowrist/Hesham122-patch-1/assets/screenshots/Screenshot%202026-12-07%20151711.png)" width="300" alt="Checkout Screen"/>
\</p>
\<p align="center">\<b>Checkout Screen\</b>\</p>

## 📱 About The Project

**Flowrist** is a flower delivery mobile application developed using Flutter and Dart.

The application provides customers with an intuitive shopping experience, allowing them to explore flower collections, browse categories, manage their shopping carts, and place orders.

The project focuses on scalable architecture, clean code principles, efficient state management, REST API integration, and location-based services.

## ✨ Features

- 🏠 **Home:** Browse featured products and flower collections.
- 🌺 **Categories:** Explore flowers by different categories.
- 🛍️ **Product Browsing:** Discover available flowers and product details.
- 🛒 **Shopping Cart:** Manage selected products and shopping cart items.
- 👤 **Profile:** Access and manage user profile information.
- 🔐 **Authentication:** User authentication and secure token management.
- 🌍 **Maps Integration:** Interactive maps using OpenStreetMap.
- 📍 **Location Services:** Location-based functionality.
- 🚚 **Driver Tracking:** Companion driver tracking application for monitoring delivery progress.
- 🔔 **Push Notifications:** Firebase Cloud Messaging integration.

## 📸 Screenshots

\<p align="center">   \<img src="assets/screenshots/home.png" width="200" alt="Home Screen"/>   \<img src="assets/screenshots/categories.png" width="200" alt="Categories Screen"/>   \<img src="assets/screenshots/cart.png" width="200" alt="Shopping Cart"/> \</p>

\<p align="center">   \<img src="assets/screenshots/profile.png" width="200" alt="Profile Screen"/>   \<img src="assets/screenshots/map.png" width="200" alt="Map Screen"/> \</p>

## 🛠️ Tech Stack

| Category             | Technologies             |
| -------------------- | ------------------------ |
| Framework            | Flutter                  |
| Programming Language | Dart                     |
| State Management     | BLoC / Cubit             |
| Architecture         | Clean Architecture       |
| Design Principles    | SOLID Principles         |
| Design Patterns      | Repository Pattern       |
| Dependency Injection | GetIt, Injectable        |
| Networking           | Dio, Retrofit            |
| Navigation           | GoRouter                 |
| Maps                 | Flutter Map              |
| Map Provider         | OpenStreetMap            |
| Routing Engine       | OSRM                     |
| Notifications        | Firebase Cloud Messaging |
| Secure Storage       | Flutter Secure Storage   |
| Serialization        | json_serializable        |
| Code Generation      | build_runner             |
| Version Control      | Git & GitHub             |

## 🏗️ Project Architecture

The application follows **Clean Architecture**, ensuring separation of concerns, maintainability, testability, and scalability.

The codebase is divided into three main layers:

### 1. Presentation Layer

Responsible for user interface and application interaction.

- Screens and Widgets.
- Cubits and States.
- UI state management.
- User interaction handling.

### 2. Domain Layer

Contains the core business logic of the application.

- Entities.
- Use Cases.
- Repository Contracts.

### 3. Data Layer

Responsible for data management and external communication.

- Data Sources.
- API Services.
- Models.
- Repository Implementations.
- JSON Serialization.

## 🔌 Backend Integration

The application communicates with backend services through RESTful APIs.

Key technologies and practices:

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

The driver application supports delivery-related workflows and location tracking, helping connect the customer ordering experience with the delivery process.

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
git clone <repository-url>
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

As a Flutter Developer, my responsibilities included:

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

\<p align="center">
&#x20; \<b>Built with ❤️ using Flutter & Dart\</b>
\</p>
