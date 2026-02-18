# FocusGlow - Project TODO

## Phase 1: Projekt-Setup & Datenbankschema
- [x] Datenbankschema mit Tabellen für Sessions, Statistiken, Lernmethoden-Daten, Kalender-Einträge erstellen
- [x] Backend-API-Struktur planen und tRPC-Router organisieren
- [x] Purple-Glow Design-System in Tailwind CSS definieren

## Phase 2: Backend-API
- [x] Sessions-API (create, read, update, delete, list)
- [x] Session-Review-API (save rating, notes, reflection)
- [x] Statistik-Berechnungs-API (Produktivitätstrend, Vergleiche)
- [x] Kalender-API (create, read, update, delete, list events)
- [x] Lernmethoden-Daten-API (persist user data for each method)
- [ ] KI-Analyse-API (Zusammenfassungen, Quiz-Generierung)

## Phase 3: Dashboard
- [x] Dashboard-Layout mit Übersicht vergangener Sessions
- [x] Session-Statistiken-Widget (Dauer, Thema, Bewertung)
- [x] Produktivitätstrend-Anzeige
- [x] Session-Reviews einsehbar machen
- [x] Buttons: "Session starten", "Kalender / Planung", "Lernmethoden"

## Phase 4: Session-Setup & Timer
- [x] Session-Setup-Screen mit konfigurierbarer Dauer (15-120 Min)
- [x] Pausenzeit-Eingabe
- [x] Thema/Fokusfeld als Freitext
- [x] Fokus-Sounds integrieren (Regen, 40-Hz-Fokus-Wellen, White Noise, Lo-Fi)
- [x] Sound-Steuerung (pausieren, wechseln)
- [x] Timer-Screen mit großem futuristischem Countdown (Purple-Glow)
- [x] Pause/Stop-Funktionen im Timer
- [x] Soundsteuerung ohne Screenwechsel

## Phase 5: Session-Review & Statistiken
- [x] Session-Review-Screen nach Timer-Ende
- [x] Bewertungs-Slider (1-100)
- [x] Notiz/Reflexions-Eingabe
- [x] Automatische Speicherung
- [x] Statistik-Visualisierungen (Produktivitätsverlauf, Vergleiche)
- [x] Minimalistische Chart-Designs

## Phase 6: Kalender-Feature
- [x] Kalender-Komponente mit Tages- und Wochenansicht
- [x] Lernzeiten planen (z.B. "18:00 Latein lernen")
- [x] Erinnerungsfunktion (optional)
- [x] Kalender-Daten persistieren

## Phase 7: Lernmethoden-Bereich
- [x] Lernmethoden-Hub-Seite mit Übersicht aller 11 Methoden
- [ ] Doodling/Visual Notes - digitales Zeichenblatt
- [ ] Mind Mapping Tool - interaktives Mindmap-Tool
- [ ] Active Recall - Fragekarten erstellen und abfragen
- [ ] Spaced Repetition - automatischer Wiederholungsplan
- [ ] Feynman-Methode - Erklärungsfeld
- [ ] Cornell-Notizen - strukturierte Notizvorlage
- [ ] Blurting - freies Niederschreiben nach Lernphase
- [ ] Pomodoro-Reflection - kurze Reflexion nach Session
- [ ] Leitner-Karteikartensystem - digitales Karteikastenprinzip
- [ ] Dual Coding - Text + Skizze Split-Screen
- [ ] SQ3R-Lesemethode - strukturierter Lesemodus mit Notizfeldern

## Phase 8: KI-gestützte Analyse & Intelligente Erinnerungen
- [ ] KI-Analyse von Lernnotizen implementieren
- [ ] Automatische Zusammenfassungs-Generierung
- [ ] Quiz-Fragen automatisch generieren
- [ ] Verbesserungsvorschläge basierend auf Lerninhalten
- [ ] E-Mail-Erinnerungen für geplante Sessions
- [ ] In-App-Benachrichtigungen für Spaced-Repetition
- [ ] Intelligente Erinnerungs-Planung

## Phase 9: Design & Responsive
- [x] Purple-Glow-Design auf allen Screens finalisieren
- [x] Responsive Design für Mobile, Tablet, Desktop
- [ ] Performance-Optimierung
- [ ] Flüssige Animationen und Übergänge
- [ ] Störungsfreies Arbeits-Erlebnis

## Phase 10: Testing & Deployment
- [x] Unit-Tests für Backend-APIs (18 Tests - alle bestanden)
- [ ] Integration-Tests für kritische Flows
- [ ] Browser-Tests für UI
- [ ] Performance-Tests
- [ ] Deployment vorbereiten
- [ ] Finale Überprüfung und Präsentation


## Änderungen & Verbesserungen
- [x] Mindestdauer für Sessions von 15 auf 1 Minute reduzieren


## Phase 7 (Erweitert): Interaktive Lernmethoden-Trainingsbereich
- [x] Doodling/Visual Notes - Canvas mit Stift, Marker, Radierer und Farben
- [x] Mind Mapping - Interaktives Tool mit Knoten, Verschieben, Verbinden, Zoom/Drag
- [x] Active Recall - Flashcard-Creator mit Frage/Antwort und Selbsttest-Modus
- [x] Spaced Repetition - Automatische Wiederholintervalle und Kartenpriorisierung
- [x] Feynman-Methode - Schreibfeld mit optionaler Audioaufnahme und Schwierigkeitsmarker
- [x] Cornell-Notizen - Template mit Notizbereich, Stichwortspalte und Zusammenfassung
- [x] Blurting - Timer + Freitextfeld mit optionalem Vergleich zu Originalnotizen
- [x] Pomodoro-Reflection - Reflexionsfragen (Was lief gut, schwierig, nächster Fokus)
- [x] Leitner-Karteikartensystem - Digitale Boxenstruktur mit automatischem Verschieben
- [x] Dual Coding - Split-Screen mit Textnotizen links und Skizzenbereich rechts
- [x] SQ3R-Lesemethode - Geführter Lesemodus mit Fragen, Notizen, Zusammenfassung
- [x] "Zur Pause hinzufügen"-Button für alle Methoden
- [x] Fortschritt-Speicherung optional

## Phase 8: Pausen-Hub
- [ ] Eigener "Pausen-Hub" Bereich
- [ ] Alle hinzugefügten Pause-Methoden dort startbar
- [ ] Schneller Wechsel zurück zum Timer
- [ ] Pause-Aktivitäten-Integration in Session-Flow


## Bugs & Fixes
- [x] Lernmethoden-Links funktionieren nicht - Routes und Navigation verbinden


## Audio-Integration
- [x] YouTube Audio-Dateien herunterladen und auf S3 hochladen
- [x] Audio-URLs in Timer-Component integrieren
- [x] Audio-Player mit Play/Pause/Volume-Kontrolle
- [ ] Audio-Auswahl im Session-Setup funktionsfähig machen


## Bugs - Priorität Hoch
- [x] Audio-Sound startet nicht automatisch - Browser-Autoplay-Richtlinien beheben
- [x] Timer hat hardcodierte Werte (25 Min, Mathematik) - Session-Konfiguration vom Setup übertragen

- [x] Audio-Element mit leerem src-Attribut - behoben durch konditionelles Rendering


## Phase 8: KI-Assistent
- [x] Backend-API für KI-Funktionen (Notizen optimieren, Zusammenfassung, Q&A)
- [x] AI Assistant Component mit Chat-Interface
- [x] Notizen-Optimierungs-Funktion
- [x] Zusammenfassungs-Funktion
- [x] Q&A-Funktion mit Kontextverständnis
- [x] Minimierbare Sidebar im Timer
- [x] KI-Assistent im SessionReview integrieren


## UI-Verbesserungen
- [x] KI-Assistent-Fenster: klein, unten links, frei bewegbar und skalierbar
- [x] KI-Assistent einklappbar (Collapse/Expand)
- [x] KI-Assistent auf Home-Bildschirm anzeigen


## Phase 9: Erweitertes Statistik-Modul mit KI-Integration
- [x] Backend-API für erweiterte Statistik-Analysen (pro Lernmethode, Fokuskurve, Muster)
- [x] KI-Analyse von Produktivitätsmustern und Lerntrends
- [x] Automatische Zusammenfassungen von Statistiken
- [x] Intelligente Empfehlungen basierend auf Bewertungen
- [x] Detaillierte Analyse pro Lernmethode
- [x] Fokuskurve über die Zeit
- [x] Verbesserte Statistik-Seite mit KI-Assistent
- [x] Trend-Analyse und Pattern-Recognition


## Bugs - Priorität Mittel
- [x] Lernzeit-Statistik wird weiß beim Hovern - subtile Hervorhebung statt vollständige Farbänderung


## Neue Features
- [x] Session-Historie Seite mit Tabelle/Liste aller Sessions
- [x] Session-Details: Thema, Dauer, Bewertung, Produktivitätsindex
- [x] Filterung und Sortierung nach Datum, Thema, Dauer, Bewertung
- [x] Link zu Session-Historie im Dashboard


## Phase 10: Dashboard-Verbesserung
- [x] Entferne "Recent Sessions" Tab
- [x] Mache Schnellzugriff-Buttons prominenter (größer, besseres Layout)
- [x] Reorganisiere Dashboard-Layout für bessere Zugänglichkeit

## Phase 11-12: Umfassendes Workflow-System
- [x] Datenbankschema für Workflows, Workflow-Steps, Workflow-Templates
- [x] Backend-API für Workflow CRUD, Step Management
- [x] Workflow-Builder UI mit flexiblem Step-Editor
- [x] Workflow-Executor mit mehrstufigen Sessions und Pausen
- [x] Session-Gruppierung nach Thema
- [x] Automatische Task-Priorisierung
- [x] Erinnerungsprompts für Sessions und Pausen
- [x] Workflow-Vorlagen speichern und laden
- [x] Workflow-Completion-Analyse durch KI-Assistent
- [x] Produktivitäts- und Fokus-Auswertung nach Workflow


## Workflow-Bugs - Priorität Hoch (BEHOBEN)
- [x] Timer läuft nicht im Workflow-Executor
- [x] Workflows speichern nicht in der Datenbank
- [x] Keine Zurück-Buttons im Workflow-Menu
- [x] Workflow-Abschluss funktioniert nicht
- [x] KI-Analyse-Popup statt In-App-Integration
- [x] Bewertung auf Produktivitätsindex (1-100) ändern statt 1-5
- [x] Gespeicherte Workflows beim Session-Start auswählbar machen

## Phase 13: Gespeicherte Workflows Bereich
- [x] Workflows-Übersicht Seite mit Tabelle/Karten aller gespeicherten Workflows
- [x] Workflow-Details Modal/Seite mit Steps und Metadaten
- [x] Workflow starten Button
- [x] Workflow bearbeiten Button (zu WorkflowBuilder)
- [x] Workflow löschen mit Bestätigung
- [x] Filterung und Sortierung nach Name, Dauer, Datum
- [x] Link zum Workflows-Bereich im Dashboard


## Phase 9-12: Statistik- & Routinen-Verbesserungen
- [ ] Routinen-Datenbankschema (routines, routineActivities, routineExecutions, routinePoints)
- [ ] Vordefinierte Routinen: Morgenroutine, Abendfokus, Mittagspause
- [ ] Backend-API für Routinen (create, list, execute, getPoints)
- [ ] Routinen im Kalender auswählbar machen
- [ ] Benutzerdef. Routinen erstellen und verwalten
- [ ] Punkte-Tracking für Routinen-Aktivitäten
- [ ] Statistik-Verbesserung: Produktivitätstrends (Tages-/Wochenansicht)
- [ ] Statistik-Verbesserung: Lernzeit pro Tag (Tages-/Wochenansicht)
- [ ] Datenerfassung für beide Metriken korrekt implementieren
- [ ] Schnellzugriff-Widget für Sessions und Workflows
- [ ] KI-Analyse in Statistiken: Mustererkennung
- [ ] KI-Analyse: Wochenauswertung mit Punkte- und Produktivitätsvergleich
- [ ] KI-Analyse: Routinen-Empfehlungen basierend auf Daten
