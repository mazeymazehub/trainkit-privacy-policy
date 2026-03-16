# Datenschutzerklärung – TrainKit

**Letzte Aktualisierung:** März 2026
**Entwickler:** Martin Zanker
**Kontakt:** martinzankerdevelopment@gmail.com

---

## 1. Allgemeines

Die App **TrainKit** ist eine iOS-Anwendung zur Erstellung und Verwaltung von Lauftrainingsplänen. Sie nutzt Künstliche Intelligenz (Anthropic Claude API), Apple HealthKit und Apple WorkoutKit.

Diese Datenschutzerklärung informiert darüber, welche Daten die App erhebt, wie sie verarbeitet werden und zu welchem Zweck.

---

## 2. Erhobene Daten und Verwendungszweck

### 2.1 Trainingspläne und Workout-Daten (lokal)

Die App speichert folgende Daten ausschließlich lokal auf dem Gerät (via SwiftData):

- Name, Phase und Erstellungsdatum von Trainingsplänen
- Einzelne Trainingseinheiten mit Typ, Woche, Wochentag und Schrittbeschreibungen
- Sendestatus und Sendedatum an Apple Watch

**Zweck:** Verwaltung und Anzeige deiner persönlichen Trainingspläne.

### 2.2 Anthropic API-Key (lokal)

Der von dir eingegebene API-Key für die Anthropic Claude API wird ausschließlich **verschlüsselt im iOS Keychain** gespeichert. Er wird niemals in iCloud, UserDefaults oder im App-Code abgelegt.

**Zweck:** Authentifizierung gegenüber der Anthropic API zur Generierung von Trainingsplänen.

### 2.3 HealthKit-Daten (optional, nur auf Anforderung)

Wenn du die Funktion „HealthKit-Daten einbeziehen" aktivierst, liest die App folgende Daten aus deiner Apple Health-App:

- VO2 Max (letzte 30 Tage)
- Ruhepuls (letzte 30 Tage)
- Herzratenvariabilität / HRV (letzte 30 Tage)
- Lauf-Workouts (letzte 30 Tage): Distanz, Dauer, Pace, Herzfrequenz
- Schlafdauer (letzte 14 Tage)

**Diese Daten werden einmalig gelesen und als Teil des Prompts an die Anthropic API (api.anthropic.com) übertragen**, um einen personalisierten Trainingsplan zu erstellen. Sie werden **nicht dauerhaft gespeichert** und **nicht an andere Dritte weitergegeben**.

**Zweck:** Erstellung personalisierter, adaptiver Trainingspläne auf Basis deines Gesundheitszustands.

Du kannst den HealthKit-Zugriff jederzeit unter **Einstellungen → Datenschutz & Sicherheit → Health** widerrufen. Die HealthKit-Funktion ist vollständig optional.

### 2.4 WorkoutKit / Apple Watch

Wenn du eine Trainingseinheit auf deine Apple Watch planst, wird ein strukturiertes Workout über **Apple WorkoutKit** und den **WorkoutScheduler** an die native Workout-App auf der Watch übertragen.

**Zweck:** Ausführung des Trainings mit Herzfrequenz- und Pace-Alerts auf der Apple Watch.

---

## 3. Verwendete Dienste Dritter

### Anthropic Claude API

Die App nutzt die **Anthropic Claude API** (api.anthropic.com) zur KI-gestützten Generierung von Trainingsplänen. Dabei werden deine Beschreibung des Fitnesszustands sowie – bei aktivierter Funktion – die oben genannten HealthKit-Daten als Prompt übertragen.

- Anthropic speichert API-Anfragen gemäß ihrer Datenschutzrichtlinie.
- Datenschutzerklärung von Anthropic: https://www.anthropic.com/privacy

### Apple HealthKit

Die App liest Gesundheitsdaten aus der Apple Health-App. Es werden **keine Daten in HealthKit geschrieben** (außer dem impliziten Schreiben durch WorkoutKit bei der Workout-Ausführung).

- Datenschutzerklärung von Apple: https://www.apple.com/de/privacy/

---

## 4. Nicht erhobene Daten

Die App erhebt **keine** der folgenden Daten:

- Kamera oder Fotos
- GPS-Standortdaten
- Kontakte
- Kalender
- Biometrische Daten (Touch ID, Face ID)
- Personenbezogene Daten Dritter

---

## 5. Datenweitergabe an Dritte

Die einzige Weitergabe von Daten an Dritte erfolgt an die **Anthropic API**, ausschließlich zum Zweck der Trainingsplan-Generierung und nur wenn du die entsprechende Funktion aktiv nutzt. Es findet keine weitere Datenweitergabe statt.

---

## 6. Datensicherheit

- Der Anthropic API-Key wird verschlüsselt im **iOS Keychain** gespeichert.
- Alle Trainingsdaten verbleiben lokal auf dem Gerät.
- Die Kommunikation mit der Anthropic API erfolgt verschlüsselt über HTTPS.

---

## 7. Deine Rechte

Du kannst jederzeit:

- Den HealthKit-Zugriff unter **Einstellungen → Datenschutz → Health** entziehen.
- Alle Trainingsdaten in der App unter **Einstellungen → Alle Pläne zurücksetzen** löschen.
- Den API-Key unter **Einstellungen → API-Key löschen** entfernen.

---

## 8. Kontakt

Bei Fragen zum Datenschutz wenden Sie sich bitte an:

**Martin Zanker**
E-Mail: martinzankerdevelopment@gmail.com
