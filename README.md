<div align="center">

  <img src="./public/favicon.svg" alt="SkyForge Logo" width="120" height="120" />

  # ⚡ SKYFORGE
  ### **High-Fidelity Spatial Meteorological & Atmospheric Telemetry Platform**

  [![Live Demo](https://img.shields.io/badge/LIVE_DEMO-SKYFORGE_UI-00f2fe?style=for-the-badge&logo=googlechrome&logoColor=030712)](https://tyagigolu02.github.io/SkyForge_UI/)
  [![PWA Ready](https://img.shields.io/badge/PWA-INSTALLABLE_APP-38bdf8?style=for-the-badge&logo=pwa&logoColor=030712)](#progressive-web-app-pwa)
  [![Java 21](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#tech-stack)
  [![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](#tech-stack)
  [![Redis](https://img.shields.io/badge/Upstash-Redis_Cache-DC382D?style=for-the-badge&logo=redis&logoColor=white)](#architecture--caching)
  [![React](https://img.shields.io/badge/React-18_&_TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=030712)](#tech-stack)
  [![PostgreSQL](https://img.shields.io/badge/Neon-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](#database--compute-optimization)

  <p align="center">
    An enterprise-grade weather intelligence platform engineered with an <b>Abyssal Glass</b> UI, sub-millisecond Redis caching, dual OAuth/JWT security, bilingual support, and full Progressive Web App (PWA) installability.
  </p>

</div>

---

## 🎬 Product Showcase

<div align="center">
  <!-- Tip: GitHub par README edit karte waqt SkyForge_video.mp4 ko drag-and-drop karne se GitHub auto-hosted asset URL generate kar deta hai -->
  <video src="./SkyForge_video.mp4" controls width="100%" poster="./public/favicon.svg">
    Your browser does not support the video tag.
  </video>
</div>

---

## 🚀 Overview

Most weather apps simply fetch an API and render a card—**SkyForge** engineers the entire production pipeline. Built on a decoupled **Java 21 / Spring Boot + React/TypeScript** architecture, it delivers deep spatial telemetry, 14-day forecasts, 7-day historical analytics, and air quality diagnostics while remaining installable as a native app across desktop and mobile devices.

---

## ✨ Key Capabilities

- **⚡ Sub-Millisecond Redis Caching:** Powered by **Upstash Redis**, slashing cold multi-second external meteorological API calls down to sub-millisecond cache hits.
- **🌐 Deep Atmospheric Telemetry:** Real-time tracking of Temperature, "Feels Like" thermal index, Barometric Pressure ($\text{hPa}$), Humidity, Visibility, Dew Point, and Cloud Cover.
- **🌬️ Air Quality & UV Diagnostics:** Comprehensive AQI telemetry ($\text{PM}_{2.5}$, $\text{PM}_{10}$, $\text{CO}$, $\text{NO}_2$, $\text{O}_3$, $\text{SO}_2$) paired with UV radiation indexing.
- **📈 14-Day Forecast & 7-Day History:** Interactive hourly thermal/precipitation analytics alongside 14-day extended forecasting, 7-day historical weather snapshots, and live global city pins.
- **🔐 Enterprise Security & Guest Rate-Limiting:** Stateless **JWT authentication** + **Google OAuth 2.0** over **TLS 1.3**, protected by a **3-search guest rate-limiter** with hardware fingerprint locking.
- **🌍 Bilingual Experience (Hindi & English):** Seamless real-time switching between English and Hindi interfaces for wider accessibility.
- **📱 Progressive Web App (PWA):** Offline service-worker caching, auto-updating builds, and native fullscreen installation on Android, iOS, Windows, and macOS.

---

## 🛠️ Tech Stack

### **Frontend (`SkyForge_UI`)**
- **Core:** React 18, TypeScript, Vite
- **Styling & Motion:** Tailwind CSS (*Abyssal Glass* dark theme) & Framer Motion
- **PWA Engine:** `vite-plugin-pwa` with Workbox Auto-Update Service Worker
- **Hosting:** GitHub Pages (`/SkyForge_UI/`)

### **Backend (`skyForge-weather_api`)**
- **Core:** Java 21, Spring Boot 3, Spring Security (JWT + OAuth 2.0)
- **Data Pipelines:** Open-Meteo & AQI Meteorological Telemetry Engines
- **Caching Layer:** Upstash Serverless Redis
- **Database:** Neon Serverless PostgreSQL with Spring Data JPA / Hibernate
- **Hosting:** Dockerized deployment on Render

---

## 🏗️ System Architecture

```text
┌─────────────────────────┐       HTTPS / TLS 1.3       ┌──────────────────────────────┐
│   SkyForge PWA Client   │ ◄─────────────────────────► │   Java 21 Spring Boot API    │
│ (React + TS + Workbox)  │    JWT / OAuth 2.0 + FP     │  (Render • Rate-Limit/Auth)  │
└─────────────────────────┘                             └──────────────┬───────────────┘
                                                                       │
                            ┌──────────────────────────────────────────┼──────────────────────────────────────────┐
                            ▼                                          ▼                                          ▼
             ┌──────────────────────────────┐           ┌──────────────────────────────┐           ┌──────────────────────────────┐
             │     Upstash Redis Cache      │           │    Open-Meteo & AQI APIs     │           │   Neon Serverless Postgres   │
             │  (Sub-ms Telemetry Hits)     │           │  (14d Forecast & 7d History) │           │  (HikariCP Zero-Idle Pool)   │
             └──────────────────────────────┘           └──────────────────────────────┘           └──────────────────────────────┘
