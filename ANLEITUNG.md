# 📋 GitHub Drag & Drop Upload - Anleitung

## ✅ SCHRITT 1: Dateien herunterladen

Alle Dateien befinden sich hier (in `/github_upload/`):

```
github_upload/
├─ pubspec.yaml
├─ README.md
├─ .gitignore
├─ lib/
│  └─ main.dart
├─ .github/
│  └─ workflows/
│     └─ build.yml
└─ (Ihre restlichen Flutter-Dateien)
```

**Herunterladen Sie diese Dateien!**

---

## ✅ SCHRITT 2: Lokale Vorbereitung

Auf Ihrem Laptop:

1. **incident_app Ordner öffnen**
2. **Diese Dateien ERSETZEN:**
   - pubspec.yaml → von hier nutzen
   - .gitignore → von hier nutzen
   - README.md → von hier nutzen

3. **Diese Ordner hochladen:**
   ```
   lib/              (kompletter Ordner mit Ihren Dateien)
   assets/           (falls vorhanden)
   web/              (falls vorhanden)
   android/          (falls vorhanden)
   ios/              (falls vorhanden)
   ```

4. **.github/workflows/ Ordner erstellen:**
   ```
   .github/
   └─ workflows/
      └─ build.yml  (von hier nutzen)
   ```

---

## ✅ SCHRITT 3: GitHub hochladen

### **Methode 1: Drag & Drop (EMPFOHLEN!)**

1. Browser öffnen: `https://github.com/[USERNAME]/incident-app`
2. Klick: **"Code"** Tab
3. Klick: **"Add file"** → **"Upload files"**
4. **Ordner/Dateien hineinziehen:**
   ```
   pubspec.yaml
   README.md
   .gitignore
   lib/
   .github/
   (alle anderen Ordner)
   ```
5. Klick: **"Commit changes"**

### **Methode 2: Im GitHub Web-Editor**

1. **Code** Tab → **"Add file"** → **"Create new file"**
2. Dateiname: `pubspec.yaml`
3. Inhalt: kopieren von unserer Vorlage
4. **Commit changes**
5. Wiederhole für alle Dateien

---

## ✅ SCHRITT 4: Automatischer Build startet!

Nach dem Commit:

1. Klick: **"Actions"** Tab
2. Sie sehen einen laufenden Build ⏳
3. Warten Sie auf ✅ (grüner Haken)
4. **Artifacts** downloaden: `flutter-web-build`

---

## ✅ SCHRITT 5: Zu Strato hochladen

1. ZIP-Datei extrahieren
2. **Alles nach:** `/app/web/` auf Strato hochladen

```
https://app.innovationdesk.de/app/web/
→ Sollte jetzt die App zeigen!
```

---

## 🎯 FERTIG!

Ihre App läuft auf:
- 🌐 `https://app.innovationdesk.de/app/web/` (PWA)
- 📱 iOS App (App Store)
- 📱 Android App (Play Store)

---

## ❓ PROBLEME?

**Wenn Build fehlschlägt:**
- Prüfen Sie: **"Actions"** → Build anklicken
- Sehen Sie die Fehler-Logs
- Meist: `pubspec.yaml` Fehler

**Lösung: Lokale Fehler beheben + erneut hochladen!**

---

Viel Erfolg! 🚀
