<div align="center">

<img src="https://img.shields.io/badge/Status-Live%20in%20Production-brightgreen?style=for-the-badge" alt="Live"/>
<img src="https://img.shields.io/badge/.NET-10-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 10"/>
<img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
<img src="https://img.shields.io/badge/Azure-Cloud-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure"/>
<img src="https://img.shields.io/badge/iOS%20%26%20Android-Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white" alt="Mobile"/>

# 🚗 Carzz — Australian Vehicle Marketplace

### A full-production vehicle marketplace platform (web + iOS + Android)
### Built entirely solo · Comparable to Carsales.com.au

**[🌐 Visit Live Site → carzz.com.au](https://carzz.com.au)**

</div>

---

## 📌 What is Carzz?

Carzz is a full-stack, production-grade Australian vehicle marketplace — think Carsales.com.au — designed, architected, and built entirely by one developer (me) from the ground up.

It covers the full marketplace experience:
- 🔍 Search & filter vehicles with postcode-based radius search
- 📋 List vehicles for sale with full specs, photos & video
- 💬 In-app real-time messaging between buyers and sellers
- 🔔 Multi-channel notifications (push, email, in-app)
- 💳 Stripe-powered vehicle boost/promotion system
- 📱 Native iOS & Android apps with full feature parity to web
- 🔐 Full authentication stack with Google OAuth & security hardening

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                             │
│  React.js (Vite)     iOS App (Capacitor)    Android (Capacitor) │
│  Redux Toolkit        Push Notifications     Push Notifications  │
│  Bootstrap 5          APNs                   FCM                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTPS / WebSocket (SignalR)
┌───────────────────────────▼─────────────────────────────────────┐
│                      API LAYER (Azure)                          │
│           ASP.NET Core (.NET 10) — Azure App Services           │
│                                                                 │
│  REST API  │  SignalR Hub  │  Background Services  │  Auth      │
│  EF Core   │  Notifications │  Saved Search Alerts │  reCAPTCHA │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                      DATA LAYER                                 │
│   Azure SQL Database        Azure Blob Storage (Images/Videos)  │
│   Entity Framework Core     Azure Static Web Apps (Frontend)    │
└─────────────────────────────────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                      CI/CD (GitHub Actions → Azure)             │
│   Build → Test → Deploy (zero-downtime) · Secret Management     │
└─────────────────────────────────────────────────────────────────┘
```

---

## ⚙️ Full Tech Stack

### Backend
| Technology | Purpose |
|---|---|
| ASP.NET Core (.NET 10) | Web API framework |
| Entity Framework Core | ORM + database migrations |
| SignalR | Real-time in-app messaging & notifications |
| .NET Background Services | Saved search alerts, scheduled jobs |
| Identity + JWT | Authentication & authorisation |
| reCAPTCHA v3 | Bot protection on auth & enquiry endpoints |
| HMAC-SHA256 | Stateless email unsubscribe token generation |

### Frontend
| Technology | Purpose |
|---|---|
| React.js 18 | UI framework |
| Redux Toolkit + RTK Query | State management & API caching |
| Vite | Build tooling |
| Bootstrap 5 | Responsive layout & components |
| SignalR JS Client | Real-time messaging |

### Mobile (iOS & Android)
| Technology | Purpose |
|---|---|
| Capacitor | Cross-platform native wrapper |
| FCM (Firebase Cloud Messaging) | Android push notifications |
| APNs | iOS push notifications |
| Capacitor Plugins | Camera, storage, deep links, safe area |

### Cloud & Infrastructure
| Service | Purpose |
|---|---|
| Azure App Services | Backend API hosting |
| Azure Static Web Apps | React frontend hosting |
| Azure SQL | Relational database |
| Azure Blob Storage | Vehicle images & video storage |
| Azure DevOps | Project tracking |
| GitHub Actions | CI/CD pipeline |

### Auth & Security
| Technology | Purpose |
|---|---|
| Google OAuth 2.0 | Social login (Web + iOS + Android client IDs) |
| JWT Bearer tokens | Stateless API authentication |
| ASP.NET Identity | User management + password hashing |
| Identity Lockout | 5-attempt lockout, 30-min cooldown |
| Rate Limiting | Per-endpoint rate limiting policies |
| reCAPTCHA v3 | Invisible bot scoring on sensitive routes |
| ForwardedHeaders | Correct IP extraction behind Azure proxy |

### Payments
| Technology | Purpose |
|---|---|
| Stripe API | Vehicle boost/promotion purchase flow |

---

## ✨ Key Features

### 🔍 Search & Discovery
- Postcode-based radius search with a `Postcode` entity and seeded data
- Multi-select filtering: make, model, year, price, body type, fuel, transmission, drive, seats, colour
- Saved search alerts — users save filters; background service notifies on new matches
- Previous price snapshot logic showing price drops
- Compare up to 4 vehicles side-by-side with collapsible spec sections and best-value highlighting

### 📋 Vehicle Listings
- Full listing creation with step-by-step form (SellYourCar)
- Smart form defaults and postcode typeahead autocomplete
- Image upload (up to 2MB per image) + video upload (up to 10MB)
- Step 4 review with mobile-first hero image and overlaid metadata
- Body types: sedan, hatchback, ute, coupe, wagon, van, convertible, SUV

### 💬 Messaging
- Real-time in-app chat via SignalR
- Car enquiry system with full audit trail, IP logging, and reCAPTCHA scoring
- Unread message badge on mobile bottom tab bar
- WhatsApp-style foreground push notification handling

### 🔔 Notification System
- **15+ notification types** (new message, price drop, saved search match, listing approved, etc.)
- **4 delivery channels:** WebPush, FCM (Android), APNs (iOS), Email, SignalR in-app
- User notification preference centre with master email toggle
- Stateless unsubscribe tokens via HMAC-SHA256 (no DB storage needed)
- Email unsubscribe redirect handling

### 📱 Mobile Apps (iOS & Android)
- Full feature parity with web
- Native push notifications (FCM + APNs)
- Safe-area-aware layout (`env(safe-area-inset-top/bottom)`)
- Bottom tab bar with unread badge
- In-app push notification banners (foreground handling)
- Deep link support
- App icon generation via `@capacitor/assets`

### 💳 Boost / Promotions (Stripe)
- Stripe payment-driven vehicle boost system
- Listing promotion tiers: PremiumAd → HomepageBanner → FeaturedBanner → SidebarAd
- Payment cancel/resume flow reusing existing checkout endpoints
- Migrated from legacy admin-approval flow to automated payment pipeline

### 🔐 Auth & Security
- Google OAuth (separate Web, iOS, Android client IDs validated as audiences)
- Register, login, forgot password with reCAPTCHA v3 scoring
- Account lockout (5 failed attempts → 30-min lock) with unlock-link email
- `UserLoginAttempt` entity for full auth audit trail
- Rate limiting: `enquiry-create`, `auth-login`, `auth-register` policies

---

## 📁 Repository Structure

> ⚠️ **This is a showcase repository.** The source code is kept private to protect business logic. This README documents the architecture, features, and technical decisions made throughout the build.

```
CarsProjectApi/          ← ASP.NET Core .NET 10 Backend (private)
  Controllers/           ← REST API endpoints
  Services/              ← Business logic, INotificationService, etc.
  Repositories/          ← EF Core data access layer
  Hubs/                  ← SignalR hubs
  BackgroundServices/    ← SavedSearchAlertService, etc.
  Models/                ← Domain entities
  DTOs/                  ← Request/Response transfer objects
  Migrations/            ← EF Core database migrations

CarsProjectFrontEnd/     ← React + Vite + Redux Frontend (private)
  src/
    components/          ← Reusable UI components (prefix: cz-)
    pages/               ← Route-level page components
    store/               ← Redux slices + RTK Query API
    utility/             ← Helpers, platform detection, error handling
  ios/                   ← Capacitor iOS project
  android/               ← Capacitor Android project
```

---

## 🚀 CI/CD Pipeline

```
Push to main
    │
    ▼
GitHub Actions Workflow
    ├── Build .NET 10 API
    ├── Build React (Vite)
    ├── Run tests
    └── Deploy
         ├── Azure App Services  ← Backend API
         └── Azure Static Web Apps ← React frontend
              (zero-downtime swap deployment)
```

Secrets managed via GitHub Actions secrets — never committed to source.

---

## 📐 Design Decisions & Conventions

| Decision | Choice | Why |
|---|---|---|
| ORM strategy | EF Core Code First | Full migration control, clean model-first design |
| State management | Redux Toolkit + RTK Query | Eliminates redundant fetching, clean cache invalidation |
| Mobile strategy | Capacitor (not React Native) | Single codebase, full web reuse, native plugin access |
| Notification tokens | HMAC-SHA256 stateless | No DB table needed for unsubscribe, tamper-proof |
| Auth audiences | Multi-client Google OAuth | Web + iOS + Android each have separate client IDs validated in AuthService |
| JSON casing | camelCase via `JsonNamingPolicy.CamelCase` | Consistent with JS frontend conventions |
| Safe area | `env(safe-area-inset-top/bottom, 0px)` | Works across iOS notch, Dynamic Island, Android cutouts |
| Platform detection | `isMobile()` from `platform.js` | Conditional rendering between web and Capacitor |

---

## 🛠️ Notable Technical Challenges Solved

- **Multi-platform OAuth:** Configured separate Google OAuth client IDs for Web, iOS, and Android, all validated as accepted audiences in `AuthService.cs`
- **Mobile safe area layout:** Fixed sticky buttons, chat page height, and CompareBar positioning across iOS notch and Android cutout devices
- **Push notifications in foreground:** Implemented WhatsApp-style in-app notification banners for foreground push (Capacitor doesn't show system banners while app is open)
- **Postcode radius search:** Built from scratch with a seeded `Postcode` entity and Haversine-formula-based radius filtering
- **Stateless unsubscribe:** HMAC-SHA256 signed tokens mean no `EmailUnsubscribeToken` table — tokens are verified on the fly
- **Android filter drawer cutoff:** Fixed footer being hidden by Android nav bar using `env(safe-area-inset-bottom)` with `0px` fallback
- **Dynamic Capacitor imports:** Established the pattern of `dynamic import()` for all Capacitor plugins to avoid SSR/web crashes

---

## 📊 Project Stats

| Metric | Value |
|---|---|
| Started | February 2026 |
| Status | ✅ Live in production |
| Platform | Web + iOS + Android |
| Notification types | 15+ |
| Azure services used | 5+ |
| Environments | Development, Production |
| CI/CD | GitHub Actions → Azure |

---

## 👤 Built By

**Mirza Adil Hayat** — Full-Stack Software Engineer
Sydney, Australia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/mirza-adil-hayat)
[![Live Site](https://img.shields.io/badge/Live%20Site-carzz.com.au-1B3A6B?style=flat-square&logo=googlechrome&logoColor=white)](https://carzz.com.au)
[![Email](https://img.shields.io/badge/Email-adil.hayat1994@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:adil.hayat1994@gmail.com)

---

<div align="center">
<sub>This is a showcase repository. Source code is private. Live platform: <a href="https://carzz.com.au">carzz.com.au</a></sub>
</div>
