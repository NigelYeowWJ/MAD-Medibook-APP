# 🏥 MediQ — Clinic Appointment Booking App

A cross-platform mobile app built with **Flutter** and **Firebase** that lets patients browse clinics and doctors, and book appointments in real time — replacing phone calls and walk-ins with a simple, mobile-first flow.

---

## ❗ Problem

Many clinics still rely on phone-based or walk-in appointment systems. Patients face long hold times, have no visibility of available slots, and clinics deal with double bookings, overcrowded waiting rooms, and no-shows.

## 💡 Solution

MediQ gives patients a clean mobile experience to find a clinic, pick a doctor, choose a date and time, and manage their appointments — all backed by a cloud database so every user sees the same live data.

---

## 📸 Screenshots

<table align="center">
  <tr>
    <td align="center"><b>Home</b></td>
    <td align="center"><b>Clinics</b></td>
    <td align="center"><b>Doctors</b></td>
  </tr>
  <tr>
    <td><img src="MAD/Medibook_home.png" width="220"></td>
    <td><img src="MAD/Medibook_clinic.png" width="220"></td>
    <td><img src="MAD/Medibook_doctor.png" width="220"></td>
  </tr>
  <tr>
    <td align="center"><b>Booking</b></td>
    <td align="center"><b>My Appointments</b></td>
    <td align="center"><b>Login</b></td>
    <td></td>
  </tr>
  <tr>
    <td><img src="MAD/Medibook_booking.png" width="220"></td>
    <td><img src="MAD/Medibook_appointment.png" width="220"></td>
    <td><img src="MAD/Medibook_login.png" width="220"></td>
  </tr>
</table>

### User Flow

<p align="center">
  <img src="MAD/Medibook_flowchart.png" width="700">
</p>

---

## ✨ Features

- 🔐 **Authentication** — sign up and log in with Firebase Auth
- 🏥 **Browse clinics** — view clinics with opening hours, distance, and ratings
- 👨‍⚕️ **Browse doctors** — view doctors, specialties, availability, and ratings
- 📅 **Book appointments** — select a date and time, then confirm
- 📋 **My appointments** — view upcoming bookings and manage them
- ☁️ **Cloud-synced data** — bookings stored in Cloud Firestore
- 🎨 **Consistent design system** — shared colours, text styles, spacing, and radius tokens

<!-- TODO: edit this list so it matches exactly what you built
     (e.g. cancel/reschedule, slot-conflict check, profile page). -->

---

## 🛠️ Tech Stack

| Area | Technology |
|---|---|
| Framework | Flutter (Dart) |
| Backend | Firebase Authentication, Cloud Firestore |
| Design | Figma (wireframes and UI), Google Fonts |
| Tools | VS Code, Android Emulator, Git/GitHub |

---

## 🧱 Architecture & Code Highlights

- **Model classes** (`Booking`, `Clinic`, `Doctor`) with `fromMap()` constructors to convert Firestore documents into Dart objects
- **`DataService` class** that centralises all Firestore CRUD operations, keeping UI code clean
- **Navigation** with `Navigator.push` and `MaterialPageRoute`, passing data objects through constructors
- **Custom design system** — `AppColors`, `AppTextStyle`, `AppSpacing`, `AppRadius` — applied across every screen for a cohesive look (60/30/10 colour rule)

### Project structure

<!-- TODO: replace with your real lib/ folder (run `tree lib` or copy from VS Code) -->
```
lib/
├── main.dart
├── firebase_options.dart
├── data_service.dart            # Firestore CRUD
├── home_page.dart
├── clinic_page.dart
├── clinic_details.dart
├── doctor_page.dart
├── booking_page.dart
├── create_booking.dart
├── update_booking.dart
├── kannan_file/                 # Authentication (login, sign-up, user data)
│   ├── main.dart
│   ├── auth.dart
│   ├── firebaseauth.dart
│   ├── login.dart
│   ├── signup.dart
│   ├── home.dart
│   ├── user.dart
│   └── userdataservice.dart
├── models/                      # Data models
│   ├── booking.dart
│   ├── clinic.dart
│   └── doctor.dart
├── theme/                       # Design system
│   ├── app_style.dart
│   ├── app_text_style.dart
│   └── theme.dart
├── utils/
│   ├── seed_firestore.dart      # Seeds Firestore with sample data
│   └── temp_code.dart
└── widgets/                     # Reusable UI components
    ├── booking_card.dart
    ├── booking_details.dart
    ├── clinic_card.dart
    ├── doctor_card.dart
    ├── icon_widgets.dart
    ├── test_widget.dart
    └── widgets.dart
```

---

## 🚀 Getting Started

### Prerequisites
- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- An Android emulator or physical device
- A Firebase project (free Spark plan is enough)

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO

# 2. Install dependencies
flutter pub get

# 3. Connect your own Firebase project
dart pub global activate flutterfire_cli
flutterfire configure

# 4. Run the app
flutter run
```

> ⚠️ Firebase config files are not included in this repo. Create your own Firebase project, enable **Email/Password** auth and **Cloud Firestore**, then run `flutterfire configure`.

---

## 🗂️ Firestore Data Model

```
users/{uid}          → name, email
clinics/{clinicId}   → name, hours, distance, rating, image
doctors/{doctorId}   → name, specialty, clinic, hours, rating, image
bookings/{bookingId} → userId, doctorId, date, time, status
```

<!-- TODO: adjust field names to match your actual Firestore collections. -->

---

## 👥 Team

| Name | Contribution |
|---|---|
| **Nigel** | UI design (Figma), Flutter UI and navigation, booking flow, Firestore integration, design system |
| **Kannan** | Login and sign-up |

<!-- TODO: fill in names (or GitHub handles) and confirm contributions. -->

---

## 🔮 Future Improvements

- Push notifications for appointment reminders
- Real-time slot-conflict prevention across users
- Search and filter for clinics and doctors
- Admin / clinic-staff view to confirm or manage bookings