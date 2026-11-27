# Athar (أثر) — Offline-First Astronomical Prayer Times, Qibla & Memorization Engine

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React_Native_0.86_%2F_Expo_57-000000?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/Language-TypeScript_Strict-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Styling-NativeWind_v4_Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="NativeWind" />
  <img src="https://img.shields.io/badge/Physics-Astronomical_Celestial_Math-D97706?style=for-the-badge" alt="Astronomy" />
  <img src="https://img.shields.io/badge/Hardware-Magnetometer_%26_GPS_Sensors-10B981?style=for-the-badge" alt="Sensors" />
  <img src="https://img.shields.io/badge/Database-Expo_SQLite_Embedded-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
</p>

---

## Executive Summary

**Athar (أثر)** is a mission-critical, **100% Offline-First Islamic utility and memorization platform** built with **React Native (0.86)**, **Expo 57**, and **Strict TypeScript**. Engineered with mathematical determinism, Athar computes astronomical celestial prayer times, spherical Qibla direction, and Hijri calendar conversions entirely on-device without third-party API dependencies or user tracking.

Beyond prayer calculation, Athar features an embedded **SQLite Tajweed and Memorization Vault**, real-time **hardware compass sensor calibration**, automated **prayer silent-mode scheduling**, and a **Voice Tasmee' engine** for audio recitation checking.

---

## System Architecture

```mermaid
flowchart TD
    subgraph UIComponents["📱 Native UI (React 19 • NativeWind v4 • Reanimated 4)"]
        ArcDial["ArcOfTheDay Celestial Dial"]
        Compass["Real-Time 3D Qibla Compass"]
        Reader["Digital Mushaf & Tajweed Inspector"]
        TasmeeModal["Voice Tasmee' Recitation Modal"]
        TabBar["Sovereign Minimalist Tab Bar"]
    end

    subgraph CoreEngine["📐 Deterministic Mathematical & Astronomical Core"]
        Celestial["Celestial Coordinate Engine (Solar Declination & Equation of Time)"]
        QiblaMath["Great-Circle Spherical Trigonometry (Kaaba Vector)"]
        WilayasDB["Offline Geographic Database (58 Algerian Wilayas & Global Fallbacks)"]
        AdhanAdapter["Multi-Convention Prayer Methods (MWL, ISNA, Egypt, Umm al-Qura)"]
    end

    subgraph HardwareSensors["📡 Hardware & Operating System Bridges"]
        GPS["Expo Location (High-Accuracy GPS + Coordinate Geofencing)"]
        Magnetometer["Expo Sensors (Digital Compass & Gyroscope Fusion)"]
        Audio["Expo Audio (High-Definition Adhan & Recitation Playback)"]
        Alarms["Alarm & Silent Mode Manager (Background Auto-Mute)"]
    end

    subgraph Persistence["💾 Offline Sovereign Storage"]
        SQLite[("Expo SQLite (Memorization Vault, Mistakes & Settings)")]
        FileSystem["Expo File System (Offline Audio & Mushaf Vector Assets)"]
    end

    UIComponents <--> CoreEngine
    CoreEngine <--> HardwareSensors
    HardwareSensors <--> Persistence
    UIComponents <--> Persistence
```

---

## Core Engineering & Mathematical Innovations

### 1. Deterministic Celestial & Astronomical Math Engine
* **Pure On-Device Computation:** Evaluates solar coordinates, solar declination ($\delta$), and the Equation of Time ($EoT$) directly via numerical approximation without relying on external network requests.
* **Spherical Qibla Trigonometry:** Calculates the exact great-circle bearing to Mecca ($21.4225^\circ\text{ N}, 39.8262^\circ\text{ E}$) using spherical forward azimuth equations:
  $$\theta = \text{atan2}\left(\sin(\Delta\lambda), \cos(\phi_1)\tan(\phi_2) - \sin(\phi_1)\cos(\Delta\lambda)\right)$$
* **Hardware Magnetometer Fusion:** Fuses real-time magnetometer readings with low-pass filtering to dampen hand jitter and display an ultra-smooth, responsive Qibla compass dial.

### 2. Embedded Quranic Memorization & Tajweed Vault
* **Local SQLite Schema:** Houses an offline database of user recitation milestones, Khatmah completion progress, and memorization mistakes (`mistakeVault.ts`).
* **Tajweed Rule Inspector:** Built-in heuristic analyzer identifying phoneme pronunciation rules, nasalization (*Ghunnah*), elongation (*Madd*), and stop signs.
* **Voice Tasmee' Interface:** Audio recording and playback loop via `expo-audio` allowing users to record, review, and evaluate their oral recitation against the text.

### 3. Automated Prayer Silent Mode & Audio Alarms
* **Smart Audio Scheduling:** `alarmManager.ts` orchestrates background notifications via `expo-notifications` at exact computed prayer times.
* **Silent Mode Manager:** Automatically switches device audio profiles or triggers polite silent notifications during congregational prayer windows.

### 4. 100% Offline-First Geographic Resiliency
* Bundles an embedded offline latitude/longitude atlas for all 58 Algerian Wilayas and major international metropolises, guaranteeing flawless operation in rural areas, flights, or off-grid remote settings.

---

## Project Structure

```text
Athar/
├── src/
│   ├── core/                    # Pure TypeScript computational domain logic
│   │   ├── astronomy/           # Celestial formulas, prayer methods, Qibla math
│   │   ├── alarms/              # Alarm scheduler & silent mode managers
│   │   ├── database/            # SQLite migrations, normalizers, vault services
│   │   ├── khatmah/             # Daily reading targets & completion tracking
│   │   ├── memorization/        # Tajweed inspectors & mistake vault
│   │   ├── voice/               # Quran audio playback & voice engine
│   │   └── settings/            # Offline configuration & calculation preferences
│   │
│   └── ui/                      # React Native presentation layer
│       ├── components/          # Reusable UI controls (ArcDial, Compass, Reader)
│       └── theme.ts             # Dark minimalist palette & typography tokens
│
├── assets/                      # Offline vectors, fonts, audio files
├── app.json                     # Expo 57 native configuration
├── App.tsx                      # Root component & navigation provider
├── index.ts                     # Application entrypoint
└── package.json                 # Dependencies & test scripts
```

---

## Quickstart & Local Setup

### Prerequisites
* **Node.js** >= 18.0.0
* **Expo CLI** (`npx expo`)
* Physical iOS/Android device or emulator

### 1. Installation
```bash
git clone https://github.com/Lpiks/Athar.git
cd Athar
npm install
```

### 2. Run Test Suite
```bash
npm test
# Executes Jest test suite covering astronomical math and Qibla bearings
```

### 3. Launch Development Server
```bash
npx expo start

# Run on platform
npm run android   # Android device / emulator
npm run ios       # iOS device / simulator
```

---

## Author & Engineering Credits

Architected and developed by **Abdelhadi Hammaz** ([@Lpiks](https://github.com/Lpiks))  
*Senior Full-Stack & Systems Engineer • Co-founder, Stepping Stones Agency*

Distributed under the **MIT License**.
