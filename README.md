# TrapTrace 🕵️‍♀️🔐

A gamified cybersecurity learning and investigation platform for Android.

Users learn cybersecurity concepts, solve simulated cybercrime cases, earn XP, unlock ranks, and build their investigator skills — all within a dark, investigation-themed interface.

## 📱 Features

- **Firebase Authentication** — Email/password login and registration
- **Cloud Firestore** — Persistent user progress, XP, and achievements
- **Cyber Academy** — 7 categories of lessons with interactive quizzes
- **Case Files** — 7 investigations inspired by real-world attacks:
    - Case 001: The Perfect Trap (Phishing)
    - Case 002: Midnight Access (Brute Force)
    - Case 003: The Silent Leak (Insider Threat)
    - Case 004: Operation Olympic Games (Stuxnet)
    - Case 005: The Silent Supply Chain (SolarWinds)
    - Case 006: The Cicada's Symphony (Cicada3301 Ransomware)
    - Case 007: The Pipeline Shutdown (Colonial Pipeline)
- **Gamification** — XP, ranks (Recruit → Elite Investigator), achievements
- **Investigator Profile** — Stats, achievements, activity history

## 🛠️ Tech Stack

- **Language:** Java
- **UI:** XML layouts, Material Design 3
- **Backend:** Firebase Authentication, Cloud Firestore
- **Architecture:** Activity + Fragment, Repository pattern
- **Build:** Gradle (Kotlin DSL)

## 🚀 Getting Started

### Prerequisites

- Android Studio Hedgehog (or newer)
- JDK 17
- Android SDK 34
- A Firebase project

### Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/TrapTrace.git
   cd TrapTrace
