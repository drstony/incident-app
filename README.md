# Incident Manager App

Baustellen-Dokumentations-App mit Flutter und PHP Backend.

## 🚀 Features

- ✅ Quick Capture (< 1 Min Erfassung)
- ✅ Offline-Funktionalität
- ✅ Auto-Sync zum Backend
- ✅ Foto-Upload mit Geo-Tagging
- ✅ PDF-Export
- ✅ Two-Tier System (Schnellerfassung + Detailbearbeitung)
- ✅ iOS + Android + Web

## 🛠️ Tech Stack

- **Frontend:** Flutter 3.0+ / Dart 3.0+
- **State Management:** Riverpod
- **Navigation:** GoRouter
- **HTTP:** Dio + Retrofit
- **Local DB:** SQLite
- **Backend:** PHP (Strato)
- **API:** REST

## 📦 Installation

```bash
# Dependencies installieren
flutter pub get

# Build Runner ausführen
flutter pub run build_runner build

# App starten
flutter run

# Web Build
flutter build web --release
```

## 📁 Struktur

```
lib/
├─ main.dart              # Entry Point
├─ models/                # Datenmodelle
├─ services/              # API, DB, Photo Services
├─ providers/             # Riverpod State Management
├─ screens/               # UI Screens
│  ├─ auth/
│  ├─ home/
│  ├─ incidents/
│  └─ ...
└─ widgets/               # Reusable Widgets
```

## 🔌 Backend

API läuft auf: `https://app.innovationdesk.de/api/`

**Endpoints:**
- `GET /health` - Health Check
- `GET /projects` - Liste Projekte
- `GET /incidents` - Liste Incidents
- `POST /incidents` - Neue Incident erstellen
- `POST /incidents/:id/photos` - Foto hochladen

## 🚀 Deployment

### Web (GitHub Actions)

```yaml
# .github/workflows/flutter-build.yml
# Automatischer Build bei jedem Push!
```

### Mobile

```bash
# iOS
flutter build ios --release

# Android
flutter build appbundle --release
```

## 📝 Lizenz

MIT

## 👨‍💻 Kontakt

Innovation Desk GmbH
