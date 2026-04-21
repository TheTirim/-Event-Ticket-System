# 🎟️ Event Ticket System (App + Server)

## 🇩🇪 Deutsch

Fullstack-System für Event-Einlass und Personalmanagement, bestehend aus einer Android-Staff-App und einem Python-basierten Backend.

### 🚀 Überblick
- Authentifizierung inkl. Admin-2FA  
- Schicht- und Pausenmanagement  
- QR-Ticket-Scan mit Validierung  
- Scan-Konflikt- und Sonderfallbehandlung  
- Admin-Dashboard, Benutzer- und Ticketverwaltung  
- Reporting und Statistiken  

### 📱 Android App
- Jetpack Compose (UI), MVVM, Repository-Pattern  
- QR-Scan (CameraX + ML Kit) + manueller Fallback  
- Verschlüsselte Session-Persistenz  
- Rollenbasiertes UI (Employee / Supervisor / Admin)  

### 🖥️ Backend
- Python HTTP-Server (Monolith in app.py)  
- REST-API (/api/v1) mit Bearer-Auth + 2FA  
- SQLite-Datenbank  
- Multi-Tenant via tenant_id  

### ⚙️ Setup
Server starten:
```bash
./start_server.sh
```

App bauen:
```bash
./gradlew assembleDebug
```
## Dokumentation

Zusätzlich enthält das Repository ein technisches Fachkonzept, das den aktuellen Backend-Ist-Zustand, fachliche Regeln, Persistenz, API-Verhalten und Abweichungen zu früheren Konzeptständen dokumentiert.

Siehe: `server_backend_fachkonzept.md`

### ⚠️ Einschränkungen
- Backend erforderlich (kein Offline-Modus)  
- Monolithische Architektur  
- Dev-Setup nutzt teilweise HTTP  
- 2FA aktuell nur für Admin vollständig  

---

## 🇬🇧 English

Fullstack system for event entry and staff management, consisting of an Android staff app and a Python-based backend.

### 🚀 Overview
- Authentication with optional admin 2FA  
- Shift and break management  
- QR ticket scanning with validation  
- Conflict and edge-case handling in scan workflow  
- Admin dashboard, user and ticket management  
- Reporting and statistics  

### 📱 Android App
- Jetpack Compose (UI), MVVM, repository pattern  
- QR scanning (CameraX + ML Kit) + manual fallback  
- Encrypted session storage  
- Role-based UI (employee / supervisor / admin)  

### 🖥️ Backend
- Python HTTP server (monolithic app.py)  
- REST API (/api/v1) with bearer auth + 2FA  
- SQLite database  
- Multi-tenant via tenant_id  

### ⚙️ Setup
Start server:
```bash
./start_server.sh
```

Build app:
```bash
./gradlew assembleDebug
```
## Documentation

This repository also includes a technical domain document describing the current backend state, implemented rules, data model, API behavior, and deviations from earlier concept versions.

See: `server_backend_fachkonzept.md`

### ⚠️ Limitations
- Requires running backend (no offline mode)  
- Monolithic architecture  
- Dev setup uses HTTP  
- 2FA fully implemented for admin only  
