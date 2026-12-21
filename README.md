# FoodGo

A food delivery app built with Flutter. Browse restaurants, explore menus, open a product, then go through a cart and payment flow.

<img width="1200" alt="FoodGo App" src="https://github.com/user-attachments/assets/b73236a9-82d6-4c0a-98ca-1c000c55304b" />

## What is in the app

- **Splash screen** with a clean entry animation into the app
- **Home**: search bar, category list, featured grid, restaurant and dish rows, bottom navigation
- **Product details**: portion selector, rating row, spice level, favourites, add to cart
- **Payment flow**: order summary, price breakdown, paying state and a done state
- **Reusable widget library**: custom app bar, bottom app bar, floating action button, text field, grid view, buttons and rows, all built once and reused across screens
- **Custom theme**: centralised colours and text styles in `core/utils`, with a custom font loaded from assets

## Tech stack

| Area | Used |
| --- | --- |
| Language | Dart |
| Framework | Flutter |
| Navigation | go_router |
| Structure | Feature-first (`features/splash`, `features/home`, `features/payment`) |
| Theming | Centralised `colors.dart` and `styles.dart` |
| Assets | Local images and a custom font |
| Linting | flutter_lints |

## Project structure

```
lib/
├── core/
│   ├── constants/
│   └── utils/            # app_router.dart, colors.dart, styles.dart
└── features/
    ├── splash/
    ├── home/
    │   └── presentation/
    │       ├── views/    # home_view, product_details_view
    │       └── widgets/  # 20+ reusable widgets
    └── payment/
        └── presentation/
            ├── views/
            └── widgets/
```

## Getting started

```bash
git clone https://github.com/AhmedOmarG3/FoodGoApp.git
cd FoodGoApp
flutter pub get
flutter run
```

Requires Flutter with Dart SDK 3.5.3 or newer.

## Design

UI design and screens: [Behance](https://www.behance.net/gallery/231713735/FoodGo-App)

## Roadmap

This project currently covers the UI layer end to end. The next steps I am working on:

- [ ] Add a data layer (repositories + Dio client) and move the screens onto real state
- [ ] Introduce Cubit for state management across the cart and payment flow
- [ ] Widget tests for the main flows
- [ ] GitHub Actions workflow to run `flutter analyze` and tests on every push

## Author

**Ahmed Omar Ahmed** - Flutter Developer

- GitHub: [AhmedOmarG3](https://github.com/AhmedOmarG3)
- LinkedIn: [ahmed-omar-ahmed](https://linkedin.com/in/ahmed-omar-ahmed)
- Email: ahmed.omar.mobile.dev@gmail.com
