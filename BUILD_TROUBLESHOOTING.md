# Codemagic Build Fehlerbehebung

## 🔍 Häufige Build-Fehler & Lösungen

### Fehler 1: "App.xcworkspace does not exist"
**Problem**: Falscher Pfad zum iOS Projekt
**Lösung**: Pfad auf `ios/App/App.xcworkspace` korrigieren

### Fehler 2: "Code signing failed"
**Problem**: Fehlende/ungültige Zertifikate
**Lösung**: 
- Apple Developer Account verbinden
- Automatisches Signing aktivieren

### Fehler 3: "Provisioning profile not found"
**Problem**: Kein gültiges Provisioning Profile
**Lösung**: 
- Profile in Apple Developer Portal erstellen
- Zu Codemagic hinzufügen

### Fehler 4: "npm install failed"
**Problem**: Node.js Abhängigkeiten
**Lösung**: package.json prüfen

### Fehler 5: "npx cap sync failed"
**Problem**: Capacitor Synchronisation
**Lösung**: Web-App Dateien prüfen

## 🎯 Debugging Schritte

### 1. Build-Log prüfen
- Welcher Schritt schlägt fehl?
- Was ist die genaue Fehlermeldung?

### 2. Projektstruktur prüfen
```
WORK/
├── 0/ (Web-App)
├── ios/App/App.xcworkspace
├── codemagic.yaml
└── ExportOptions.plist
```

### 3. Konfiguration prüfen
- Xcode Version korrekt?
- Bundle ID stimmt?
- Signing Einstellungen?

## 🚀 Quick Fix

### Automatisches Signing:
```yaml
signingStyle: automatic
```

### Vereinfachte Build-Konfig:
```yaml
- name: Build iOS app
  script: |
    cd ios/App
    xcodebuild -workspace App.xcworkspace \
               -scheme App \
               -configuration Release \
               -archivePath $CM_BUILD_DIR/App.xcarchive \
               archive
```

## ❓ Was ist dein genauer Fehler?

Bitte poste die exakte Fehlermeldung aus dem Codemagic Build-Log!
