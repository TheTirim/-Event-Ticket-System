# Server-Backend-Fachkonzept: Event-Einlasssystem (Ist-Zustand)

> Grundlage dieses Dokuments ist der aktuell implementierte Servercode in `app.py`.  
> Bei Abweichungen zwischen früheren Konzeptständen, `openapi.yaml`, README und Implementierung gilt der laufende Code als fachlicher Ist-Zustand.  
> Dieses Dokument beschreibt bewusst keinen Zielzustand und keine Refactoring-Architektur.

## 1. Fachliche Einordnung

Das Backend ist ein einfacher HTTP-Server auf Basis von Python `http.server` mit SQLite als Persistenz. Routing, Authentifizierung, Validierung, Geschäftslogik und Datenzugriff liegen gemeinsam in `app.py`.

Fachlich deckt der Server vier Hauptbereiche ab:

- Authentifizierung und Session-Verwaltung
- Schicht- und Pausenverwaltung
- Ticketscan und manuelle Einlassbestätigung
- Admin-Funktionen für Reporting, Benutzer- und Ticketpflege

Zusätzlich existiert eine lokale Admin-Weboberfläche unter `/admin-ui/*`, die dieselbe API nutzt.

## 2. Technische und fachliche Grundregeln

- API-Prefix ist `/api/v1`.
- Datenformat ist JSON.
- Authentifizierung geschützter Endpunkte erfolgt per Bearer-Token.
- Mandantentrennung erfolgt über `tenant_id`, standardmäßig mit Header `X-Tenant-ID` oder Fallback `DEFAULT_TENANT_ID`.
- Zeitwerte werden als UTC-ISO-8601-Strings mit `Z` gespeichert und ausgeliefert.
- Feldnamen im API-Format sind `snake_case`.
- Fehlerantworten folgen dem Format:

```json
{
  "error": {
    "code": "invalid_request",
    "message": "Beschreibung",
    "details": null,
    "request_id": "..."
  }
}
```

## 3. Tatsächliche Implementierungsstruktur

Im Ist-Zustand gibt es keine getrennte Service-, Repository- oder Validation-Schicht. Die fachliche Logik liegt direkt in den Handlern von `ApiHandler`.

Das ist für die Fachbeschreibung relevant, weil manche frühere Konzeptannahmen nicht gelten:

- Kein modularer Router-/Service-/Repository-Aufbau
- Keine eigenständige DTO-/Mapping-Schicht außerhalb von Hilfsfunktionen in `app.py`
- Keine Middleware-Pipeline wie in typischen Frameworks
- Keine harte Trennung zwischen fachlichem Konzept und technischer Umsetzung

Die Fachlichkeit ist trotzdem vorhanden, aber monolithisch umgesetzt.

## 4. Persistenzmodell im Ist-Zustand

### 4.1 Tabellen

- `users`
  - Felder: `id`, `tenant_id`, `username`, `password_hash`, `full_name`, `role`, `status`, `is_active`, `otp_secret`, `created_at`, `updated_at`
- `events`
  - Felder: `id`, `tenant_id`, `name`, `starts_at`
- `checkpoints`
  - Felder: `id`, `tenant_id`, `event_id`, `name`
- `shifts`
  - Felder: `id`, `tenant_id`, `user_id`, `event_id`, `checkpoint_id`, `status`, `started_at`, `ended_at`, `working_minutes`, `break_minutes`
- `breaks`
  - Felder: `id`, `tenant_id`, `shift_id`, `started_at`, `ended_at`, `duration_minutes`
- `customers`
  - Felder: `id`, `tenant_id`, `full_name`, `email`
- `orders`
  - Felder: `id`, `tenant_id`, `customer_id`, `event_id`, `created_at`
- `ticket_holders`
  - Felder: `id`, `tenant_id`, `full_name`, `email`
- `tickets`
  - Felder: `id`, `tenant_id`, `order_id`, `ticket_holder_id`, `event_id`, `ticket_status`, `qr_content_ref`, `checked_in_at`
- `scan_logs`
  - Felder: `id`, `tenant_id`, `ticket_id`, `user_id`, `checkpoint_id`, `event_id`, `scan_result`, `scanned_at`, `requires_manual_confirmation`, `manually_confirmed_at`, `request_id`
- `audit_logs`
  - Felder: `id`, `tenant_id`, `user_id`, `action`, `resource`, `result`, `request_id`, `created_at`, `details`

### 4.2 Relevante Relationen

- `checkpoints.event_id -> events.id`
- `shifts.user_id -> users.id`
- `shifts.event_id -> events.id`
- `shifts.checkpoint_id -> checkpoints.id`
- `breaks.shift_id -> shifts.id`
- `orders.customer_id -> customers.id`
- `orders.event_id -> events.id`
- `tickets.order_id -> orders.id`
- `tickets.ticket_holder_id -> ticket_holders.id`
- `tickets.event_id -> events.id`
- `scan_logs.ticket_id -> tickets.id`
- `scan_logs.user_id -> users.id`
- `scan_logs.checkpoint_id -> checkpoints.id`
- `scan_logs.event_id -> events.id`

### 4.3 Tatsächlich vorhandene Constraints und Schutzmechanismen

- `UNIQUE (tenant_id, username)` auf `users`
- `UNIQUE (tenant_id, qr_content_ref)` auf `tickets`
- Unique-Index für genau eine offene Schicht je User:
  - `ux_shifts_active_user ON shifts(tenant_id, user_id) WHERE ended_at IS NULL`
- Unique-Index für genau eine offene Pause je Schicht:
  - `ux_breaks_active_shift ON breaks(tenant_id, shift_id) WHERE ended_at IS NULL`
- Check-Constraints auf nichtnegative Minutenfelder in `shifts` und `breaks`
- Check-Constraints auf zeitliche Reihenfolge `ended_at >= started_at`
- Index auf `scan_logs(tenant_id, scanned_at DESC)`

Zusätzlich existieren SQLite-Trigger zur Tenant-Prüfung für:

- `shifts` gegen `users`, `events`, `checkpoints`
- `breaks` gegen `shifts`

Für andere Relationen erfolgt Tenant-Isolation überwiegend über Queries im Code.

## 5. Rollen und Status

### 5.1 Rollen

Implementierte Rollen:

- `employee`
- `supervisor`
- `admin`

### 5.2 User-Status

Im Code bekannte Statuswerte:

- `logged_out`
- `logged_in`
- `shift_active`
- `on_break`
- `shift_ended`

Wichtig: `shift_ended` ist im Ist-Zustand ein tatsächlicher `users.status`-Wert und nicht nur ein abgeleiteter Anzeigestatus.

### 5.3 Scan-Ergebnisse

Im Code bekannte `scan_result`-Werte:

- `allowed`
- `denied`
- `already_used`
- `unknown_qr`
- `unpaid`
- `cancelled`
- `blocked`
- `manual_check_required`

## 6. Fachliche Kernlogik

### 6.1 Login und Session

- Login erfolgt über `username` und `password`.
- Inaktive Accounts (`is_active = false`) werden beim Login abgewiesen.
- Nach erfolgreichem Login wird ein Bearer-Token erzeugt und im In-Memory-Sessionstore gehalten.
- Der Rückgabekontext enthält immer:
  - `user`
  - `active_shift`
  - `active_break`
  - `event`
  - `checkpoint`

Wenn keine aktive Schicht existiert, wird als Kontext standardmäßig das erste verfügbare Event und dessen erster Checkpoint geladen; falls nötig der erste Checkpoint des Tenants.

### 6.2 Admin-2FA

Im Ist-Code existieren folgende Endpunkte:

- `POST /auth/admin/verify-2fa`
- `POST /auth/2fa/verify` als Legacy-Alias

Fachlich wichtig ist jedoch:

- Der Endpunkt zur Verifikation ist implementiert.
- Ein `login_challenge_id`-basierter Vorstufen-Login wird im aktuellen `POST /auth/login` jedoch nicht erzeugt.
- Damit ist 2FA im Code nicht sauber als verpflichtender zweistufiger Login-Flow integriert.
- Gleichzeitig verlangt die Benutzerverwaltung für Admin-Konten weiterhin ein gültiges `otp_secret`.

Das bedeutet: Admin-2FA ist als fachliche Capability vorhanden, aber im aktuellen Login-Flow nicht durchgängig erzwungen.

### 6.3 Schichten

- Eine Schicht wird mit `POST /me/shifts/start` gestartet.
- Dafür sind `event_id` und `checkpoint_id` erforderlich.
- Pro User darf nur eine offene Schicht existieren.
- Beim Start wird ein neuer `shift` mit Status `shift_active` angelegt.
- Gleichzeitig wird `users.status` auf den durch `resolve_user_status(...)` berechneten Zustand gesetzt, faktisch also `shift_active`.

Beim Beenden:

- `POST /me/shifts/end` verlangt `shift_id`.
- Eine offene Pause verhindert das Schichtende mit `409`.
- Bei erfolgreichem Ende werden `ended_at`, `working_minutes`, `break_minutes` gesetzt.
- `shifts.status` wird auf `shift_ended` gesetzt.
- `users.status` wird ebenfalls auf `shift_ended` gesetzt.

Das weicht von älteren Konzeptständen ab, in denen nach Schichtende eher `logged_in` erwartet wurde.

### 6.4 Pausen

- Eine Pause kann nur innerhalb einer offenen Schicht gestartet werden.
- Pro Schicht darf nur eine offene Pause existieren.
- Beim Start wird ein `break` mit `ended_at = null` und `duration_minutes = 0` angelegt.
- Während eine Pause offen ist, wird `users.status` zu `on_break`.

Beim Pausenende:

- Erforderlich sind `shift_id` und `break_id`.
- Die Pause muss zur Schicht gehören.
- `ended_at` und `duration_minutes` werden gesetzt.
- Danach wird `users.status` wieder per `resolve_user_status(...)` ermittelt, in der Regel `shift_active`.

### 6.5 Scanlogik

`POST /scan-logs` bildet die zentrale Einlasslogik.

Pflichtfelder:

- `qr_content`
- `checkpoint_id`

Optional:

- `shift_id`

Wenn `shift_id` übergeben wird:

- Die Schicht muss offen sein
- Die Schicht muss dem angemeldeten User gehören
- `event_id` und `checkpoint_id` der Schicht müssen zum Scan-Kontext passen

Die Entscheidungskaskade im Ist-Code ist:

1. `unknown_qr`, wenn kein Ticket zum QR-Inhalt existiert
2. `denied`, wenn Ticket-Event und Checkpoint-Event nicht zusammenpassen
3. `blocked`, wenn `ticket_status = blocked`
4. `cancelled`, wenn `ticket_status = cancelled`
5. `unpaid`, wenn `ticket_status = unpaid`
6. `already_used`, wenn `ticket_status = checked_in`
7. `denied`, wenn der Status nicht in `{paid, created}` liegt
8. `manual_check_required`, wenn `qr_content` auf `-MANUAL` endet
9. sonst `allowed`

Bei `allowed`:

- Das Ticket wird per konditionalem Update auf `ticket_status = checked_in` gesetzt.
- `checked_in_at` wird gesetzt.

Bei `manual_check_required`:

- Das Ticket bleibt unverändert.
- Im `scan_log` wird `requires_manual_confirmation = true` gesetzt.

Ein `scan_log` wird immer geschrieben, auch bei Ablehnung oder unbekanntem QR.

### 6.6 Manuelle Einlassbestätigung

`POST /scan-logs/{scan_log_id}/confirm-entry` bestätigt einen zuvor als manuell bestätigungspflichtig markierten Scan.

Prüfungen im Ist-Code:

- `scan_log` muss existieren
- `requires_manual_confirmation` muss `true` sein
- `manually_confirmed_at` darf noch nicht gesetzt sein
- `ticket_id` muss vorhanden sein
- Ticket darf nicht `blocked`, `unpaid`, `checked_in` oder `cancelled` sein

Danach wird in fester Reihenfolge ausgeführt:

- Ticket auf `checked_in` setzen
- `scan_logs.manually_confirmed_at` setzen

Konflikte werden als `409 scan_conflict` zurückgegeben.

### 6.7 Datenschutz bei Ticketdaten

Bei nicht-admin Rollen werden personenbezogene E-Mail-Felder reduziert:

- `customer.email = null`
- `ticket_holder.email = null`

Für Admins werden die E-Mail-Adressen vollständig ausgeliefert.

## 7. Reporting- und Admin-Fachlichkeit

### 7.1 Dashboard

`GET /admin/dashboard` liefert im Ist-Code keine KPI-Struktur wie in älteren Konzeptständen, sondern:

- `event`
- `totals`
  - `tickets_total`
  - `checked_in_total`
  - `scan_logs_total`
  - `active_employees_total`
- `latest_scan_logs`
- `active_employee_status`

Nicht enthalten sind als eigene Felder:

- `open_tickets`
- `rejected_scans`
- `employees_on_break`

Diese Werte waren in älteren Konzeptständen vorgesehen, sind aber aktuell nicht Bestandteil der API-Antwort.

### 7.2 Mitarbeiterstatus

`GET /admin/employee-status` liefert:

- `user`
- `active_shift`
- `active_break`
- `event`
- `checkpoint`

Zusätzlich kann nach `event_id`, `checkpoint_id` und `status` gefiltert werden.

Die Statusauflösung folgt fachlich:

- `on_break`, wenn eine offene Pause existiert
- `shift_active`, wenn eine offene Schicht ohne offene Pause existiert
- sonst `users.status`

Für den Filterwert `shift_ended` gibt es Sonderlogik: Nutzer ohne offene Schicht, aber mit mindestens einer beendeten Schicht, können so gefiltert werden.

### 7.3 Zeitberichte

`GET /me/time-report` liefert:

- `user`
- `shifts`
- `breaks`
- `totals`

`totals` enthält:

- `working_minutes`
- `break_minutes`

`GET /admin/time-reports` liefert paginierte Schichtberichte mit:

- `user`
- `shift`
- `breaks`

Die Berechnung offener Schichten und Pausen erfolgt jeweils bis zur aktuellen Serverzeit.

### 7.4 Scanlisten und Statistiken

`GET /me/scan-logs`:

- paginiert
- filterbar nach `checkpoint_id`, `date_from`, `date_to`
- sortiert nach `scanned_at DESC`

`GET /admin/scan-logs`:

- paginiert
- filterbar nach `event_id`, `checkpoint_id`, `user_id`, `scan_result`, `date_from`, `date_to`
- liefert je Eintrag `scan_log`, `ticket`, `user`, `checkpoint`

`GET /admin/entry-statistics`:

- unterstützt `group_by = hour | checkpoint | scan_result | user`
- liefert `totals`, `series`, `group_by`

Legacy-Endpunkte:

- `GET /admin/dashboard/scans-per-employee`
- `GET /admin/dashboard/scans-per-checkpoint`

Diese sind weiterhin vorhanden, aber als Kompatibilitätspfade zu betrachten.

## 8. Benutzer- und Ticketpflege

### 8.1 Benutzerverwaltung

Vorhandene Admin-Endpunkte:

- `GET /admin/users`
- `POST /admin/users`
- `PATCH /admin/users/{user_id}`
- `POST /admin/users/{user_id}/activate`
- `POST /admin/users/{user_id}/deactivate`
- `POST /admin/users/{user_id}/reset-password`

Fachliche Regeln:

- `username` muss tenantweit eindeutig sein
- nur `admin` darf Benutzer verwalten
- für neu angelegte Admin-Accounts ist `otp_secret` Pflicht
- beim Patch auf Rolle `admin` muss ein gültiges `otp_secret` vorhanden oder mitgegeben werden
- `PATCH /admin/users/{user_id}` unterstützt nur partielle Änderungen an:
  - `username`
  - `full_name`
  - `role`
  - `otp_secret`
  - `is_active`

Es gibt keinen separaten Einzelabruf `GET /admin/users/{user_id}`.

### 8.2 Passwortlogik

- `POST /me/change-password` ändert nur das eigene Passwort
- `POST /admin/users/{user_id}/reset-password` setzt ein Passwort administrativ zurück
- Passwörter werden gehasht gespeichert

Im Ist-Code wird dabei nur `password_hash` und `updated_at` verändert. Ein Feld wie `password_changed_at` existiert nicht.

### 8.3 Ticketverwaltung

Vorhandene Admin-Endpunkte:

- `GET /admin/tickets`
- `GET /admin/tickets/{ticket_id}`
- `GET /admin/tickets/{ticket_id}/scan-logs`
- `POST /admin/tickets`
- `PATCH /admin/tickets/{ticket_id}`
- `POST /admin/tickets/import-csv-preview`
- `POST /admin/tickets/import-csv`
- `GET /admin/catalog`

Fachliche Regeln:

- Tickets können mit den Statuswerten `created`, `paid`, `blocked`, `cancelled` angelegt oder gepflegt werden
- `checked_in` ist kein frei pflegbarer Wartungsstatus
- Bereits eingecheckte Tickets können in der Ticketpflege nicht auf einen anderen Status zurückgesetzt werden
- `qr_content_ref` muss tenantweit eindeutig sein
- Ticketpflege kann auch `customer`, `ticket_holder`, `order.event_id` und `ticket.event_id` mit aktualisieren

CSV-Import verlangt folgende Spalten:

- `event_id`
- `qr_content`
- `ticket_status`
- `customer_full_name`
- `customer_email`
- `ticket_holder_full_name`
- `ticket_holder_email`

## 9. Transaktions- und Konfliktlogik

Im Ist-Code werden besonders kritische Vorgänge mit `BEGIN IMMEDIATE` gegen SQLite serialisiert:

- `POST /me/shifts/start`
- `POST /me/shifts/end`
- `POST /me/breaks/start`
- `POST /me/breaks/end`
- `POST /scan-logs`
- `POST /scan-logs/{scan_log_id}/confirm-entry`

Fachlich relevante Konflikte:

- zweite offene Schicht: `409 shift_already_active`
- zweite offene Pause: `409 break_already_active`
- Schichtende bei offener Pause: `409 scan_conflict`
- paralleles Einchecken desselben Tickets: `409 scan_conflict`
- doppelte manuelle Bestätigung: `409 scan_conflict`

Fachlich nicht ausführbare, aber formal gültige Requests liefern meist `422`, zum Beispiel:

- `no_active_shift`
- `manual_confirmation_required`
- ungültige Filter- oder Kontextkombinationen

## 10. Audit und Nachvollziehbarkeit

### 10.1 Tatsächlich protokollierte Aktionen

Das Backend schreibt Audit-Einträge unter anderem für:

- Login
- Logout
- 2FA-Verifikation
- Passwortänderung
- Benutzeranlage
- Benutzeränderung
- Aktivierung und Deaktivierung von Benutzern
- Passwort-Reset
- Schichtstart und Schichtende
- Pausenstart und Pausenende
- Ticketanlage und Ticketänderung
- CSV-Import
- Scan
- Manuelle Einlassbestätigung

### 10.2 Struktur des Audit-Logs

Gespeichert werden:

- `id`
- `tenant_id`
- `user_id`
- `action`
- `resource`
- `result`
- `request_id`
- `created_at`
- `details`

Wichtig: Frühere Konzeptannahmen mit separaten Feldern wie `resource_type`, `resource_id` oder `error_code` gelten im Ist-Code nicht als eigene DB-Spalten.

## 11. Legacy- und Zusatzpfade

Zusätzliche oder Legacy-Pfade im Ist-System:

- `GET /api/v1/health`
- `POST /api/v1/auth/2fa/verify`
- `GET /api/v1/admin/dashboard/scans-per-employee`
- `GET /api/v1/admin/dashboard/scans-per-checkpoint`
- `/admin-ui/*` für die lokale Weboberfläche

Legacy-Verhalten wird über `LEGACY_ROUTES_MODE` gesteuert:

- `legacy`
- `deprecate`
- `off`

## 12. Wesentliche Abweichungen zu früheren Konzeptständen

Die folgenden Punkte waren im früheren Fachkonzept anders beschrieben, treffen auf den aktuellen Ist-Zustand aber nicht zu:

- Das Backend ist kein mehrschichtiger Service-/Repository-Aufbau, sondern ein Monolith in `app.py`.
- `POST /auth/login` erzwingt aktuell keinen echten zweistufigen Admin-2FA-Login.
- `users.status` kann real `shift_ended` sein.
- `shifts.status` verwendet im Code `shift_active` und `shift_ended`, nicht `active` und `ended`.
- `GET /admin/dashboard` liefert eine andere Struktur als frühere KPI-Modelle.
- Einige früher dokumentierte Admin-Endpunkte existieren nicht, andere zusätzliche Endpunkte sind inzwischen vorhanden.
- Mehrere früher angenommene Datenfelder existieren in der Datenbank nicht, z. B.:
  - `updated_at` auf vielen Fachobjekten außerhalb von `users`
  - `last_login_at`
  - `two_factor_enabled`
  - `two_factor_secret_ref`
  - `password_changed_at`

## 13. Zusammenfassung

Das aktuelle Backend ist fachlich funktionsfähig für Einlass, Schichtbetrieb, Reporting sowie Admin-Benutzer- und Ticketpflege. Das System ist jedoch als monolithische Python-/SQLite-Implementierung umgesetzt, nicht als die in älteren Konzeptständen beschriebene Zielarchitektur.

Für fachliche Entscheidungen über den aktuellen Serverstand sollten deshalb immer die konkret implementierten Regeln aus `app.py` maßgeblich sein.
