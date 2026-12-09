# Flutter Shopping App

A shopping app prototype built with Flutter and Dart. It includes user login and registration screens, a product listing, and a shopping cart with quantity and total-price calculations.

## Features

- Login and sign-up screens with form validation.
- Product listing with images, descriptions, and prices.
- Add products to the shopping cart.
- Increase or decrease product quantities.
- Automatically calculate the cart total.
- Bottom navigation for Home, Cart, Orders, and Profile.

## Technologies

- Flutter
- Dart
- Provider for state management
- HTTP for API requests

## Project Structure

```text
flutter_kicks/
└── kicks/
    ├── assets/
    │   └── images/
    ├── fonts/
    ├── lib/
    │   ├── Screens/
    │   │   ├── cart_card.dart
    │   │   ├── home.dart
    │   │   ├── login_screen.dart
    │   │   ├── product_card.dart
    │   │   └── signup_screen.dart
    │   ├── model/
    │   │   ├── cart.dart
    │   │   ├── cart_item.dart
    │   │   ├── product.dart
    │   │   └── user.dart
    │   ├── service/
    │   │   └── auth_api.dart
    │   └── main.dart
    ├── test/
    └── pubspec.yaml
```

## Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Android emulator, iOS simulator, or a connected device

### Installation

Clone the repository:

```bash
git clone https://github.com/ariamkidanemariam/flutter_kicks.git
```

Navigate to the Flutter project:

```bash
cd flutter_kicks/kicks
```

Install dependencies:

```bash
flutter pub get
```

Run the application:

```bash
flutter run
```

## Current Limitations

- Products are currently loaded from sample data.
- Authentication screens are not yet connected to a working login and registration flow.
- Orders and Profile sections are placeholders.
- The existing widget test still needs to be replaced with tests for the shopping app.
