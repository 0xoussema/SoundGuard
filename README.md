# 🎧 SoundGuard

<h3 align="center">Your Sound. Your Safety. Your Awareness.</h3>

<p align="center">
  A modern Android application for monitoring noise exposure, visualizing sound levels, and understanding daily acoustic environments.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/UI-Jetpack_Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-Room-00BCD4?style=for-the-badge" />
</p>

---

## 🌌 About SoundGuard

SoundGuard is an Android application designed to make noise exposure easier to understand through noise monitoring, visual analytics, and organized measurement history.

Combining a modern dark-themed interface with local data storage and interactive charts, SoundGuard provides users with a clear overview of their acoustic environment.

> **The goal:** Turn noise readings into understandable information.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📡 Noise Monitoring | Live simulated noise readings in decibels (dB). |
| 🎚️ Noise Classification | Quiet, Moderate and High noise categories. |
| ⏱️ Exposure Tracking | Tracks exposure duration while the app is running. |
| 📊 Data Visualization | Interactive chart displaying recent noise readings. |
| 📈 Daily Statistics | Average noise, peak noise and reading statistics. |
| 🗂️ Noise History | Locally stored readings organized by date. |
| 🔎 History Filters | Today, 7 Days, 30 Days and All. |
| 📄 CSV Reports | Export and share measurement history. |

---

## 🎨 Application Preview

<p align="center">
  <b>Dashboard</b>
</p>

<p align="center">
  <img src="screenshots/dashboard.png" width="280" alt="SoundGuard Dashboard"/>
</p>

<p align="center">
  <b>Noise Analytics</b>
</p>

<p align="center">
  <img src="screenshots/analytics.png" width="280" alt="SoundGuard Analytics"/>
</p>

<p align="center">
  <b>Measurement History</b>
</p>

<p align="center">
  <img src="screenshots/history.png" width="280" alt="SoundGuard History"/>
</p>

---

## 🛠️ Technologies

- **Kotlin** — Main programming language.
- **Jetpack Compose** — Modern declarative UI.
- **Material 3** — Interface components.
- **Room Database** — Local data persistence.
- **Kotlin Coroutines & Flow** — Asynchronous operations and reactive data.
- **MPAndroidChart** — Noise history visualization.
- **Android Studio** — Development environment.

---

## 🏗️ Architecture

```text
SoundGuard
│
├── UI Layer
│   └── Jetpack Compose Screens
│
├── ViewModel
│   └── Application State
│
├── Repository
│   └── Data Management
│
├── Database
│   └── Room
│
└── Utilities
    └── CSV Export
```

---

## 🚀 Getting Started

### Requirements

- Android Studio
- Android SDK
- Kotlin support
- Android emulator or compatible Android device

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/0xoussema/SoundGuard.git
```

**2. Open the project**

Open the cloned project in Android Studio.

**3. Synchronize Gradle**

Allow Android Studio to configure the required dependencies.

**4. Run the application**

Launch SoundGuard on an emulator or compatible Android device.

---

## ⚠️ Development Status

The current version uses **simulated noise readings** for development and demonstration.

It does not yet use a physical microphone or external sensor to measure actual environmental sound levels.

The monitoring interface, exposure tracking, statistics, local history, filtering, and CSV reporting workflows are implemented.

---

## 👨‍💻 Developer

<p align="center">
  <b>Oussema Ayari</b>
  <br/>
  Embedded Systems & Android Development
  <br/><br/>
  <a href="https://github.com/0xoussema">
    <img src="https://img.shields.io/badge/GitHub-0xoussema-181717?style=for-the-badge&logo=github" />
  </a>
</p>

---

<p align="center">
  <b>SoundGuard</b>
  <br/>
  <i>Listen to your environment. Understand your exposure.</i>
</p>