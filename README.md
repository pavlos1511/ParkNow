# ParkNow – Parking-Sharing Mobile App

ParkNow is an Android app for sharing private parking spots. **Hosts** list their spots and earn money from them. **Drivers** find free spots on a map, book a time slot, pay and chat with the host, all in one app.

> Team project for the *Human–Computer Interaction* course, School of Electrical & Computer Engineering, National Technical University of Athens (NTUA), 2025–26.
> Team: **Pavlos Markopoulos**, **Dimitrios Rigos**

**Tech stack:** Flutter (Dart) · Firebase Authentication · Cloud Firestore · Firebase Storage · Google Maps SDK · Geolocator / Geocoding · go_router

---

## Features

**For drivers**
- Live map of available spots with markers, search and filters
- Spot details with photos, pricing and reviews
- Booking with a date picker and an hourly timeline slider that shows free slots
- Card payment flow, active-booking view and booking history
- Favourites and reviews

**For hosts**
- Separate host mode with its own navigation
- Add and manage parking spaces, with photos and a location picker on the map
- Booking statistics and earnings overview
- Messages with drivers

**Shared**
- Email sign-up and login with role selection (driver / host)
- Real-time chat between drivers and hosts, built on Firestore streams
- Profile editing and image upload to Firebase Storage

## Architecture

```text
lib/
├── core/
│   ├── data/        # services: parking, chat, storage (Firestore / Firebase Storage)
│   ├── firebase/    # Firebase initialisation
│   ├── models/      # data models
│   ├── state/       # app state
│   └── theme/       # design system (colours, typography)
└── features/        # one folder per screen group:
                     # auth, onboarding, home, search, filters, spot, details,
                     # booking, payment, chat, favorites, reviews, profile, host
```

All data lives in Firebase, so no local database or backend server is needed.

## Running it locally

**Requirements:** Flutter SDK, and an Android device or emulator **with Google Play Services**, which Google Maps needs. On an emulator, pick a "Google APIs" image.

```bash
git clone https://github.com/pavlos1511/ParkNow.git
cd ParkNow
flutter pub get
flutter run
```

**Demo account:** `b@gmail.com` / `123456`

## Documentation

The full course documentation, with installation instructions, technical requirements and a suggested test walkthrough, is in [`docs/README_el.md`](docs/README_el.md) (in Greek).
