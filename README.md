Playlist Flow Optimizer – Architektur & Showcase
Projektüberblick
Dieses Repository stellt eine technisch reduzierte Showcase-Version einer modular aufgebauten Desktop-Anwendung zur strukturierten Organisation und Optimierung von DJ-Playlists dar.
Der Fokus liegt auf:
klarer Systemarchitektur
modularer Trennung von Logik und UI
regelbasierter Sortier-Engine
erweiterbarer Phasen- und Konfliktlogik
Die produktive Version des Projekts wird privat weiterentwickelt.

Tech Stack

Python 3.12
CustomTkinter (Desktop UI)
JSON-basierte Datenpersistenz
Modulare Core-Engine
Git Version Control
Virtual Environment Isolation
Architektur
Das Projekt folgt einer modularen, logisch getrennten Architektur mit klarer Verantwortungsstruktur zwischen UI, Core-Logik und Datenverwaltung.
Projektstruktur
Code kopieren

playlist-flow/
├── core/
│    ├── auto_sort.py
│    ├── party_anchors.py
│    ├── favorite_chains.py
│    ├── playlist.py
│    └── csv_loader.py
│
├── ui/
│    ├── main_window.py
│    ├── tab_playlist.py
│    ├── tab_favorites.py
│    ├── tab_party_anchors.py
│    └── tab_add_songs.py
│
├── data/
│    ├── playlist_anchors.json
│    ├── favorite_chains.json
│    └── song_phase_labels.json
│
└── app.py

Layer-Verantwortlichkeiten

Core Layer

Enthält die vollständige Business-Logik.
Auto-Sort Engine
Strong Chain Verarbeitung
Party Anchor Priorisierung
Konfliktregel-Management
Phasenverteilung
Der Core Layer kennt keine UI-Komponenten.

UI Layer

Verantwortlich für:
Benutzerinteraktion
Darstellung der Playlist
Konfigurationsoptionen
Konfliktsteuerung
Die UI ruft ausschließlich definierte Core-Funktionen auf.

Data Layer

Leichtgewichtige Persistenz via JSON.
Speicherung von Chains
Speicherung von Party Anchors
Speicherung von Phasenlabels
Die Datenstruktur ist bewusst simpel gehalten, um Portabilität und Wartbarkeit zu gewährleisten.
Architekturprinzipien

Trennung von Verantwortung

UI → Core
Data → Core
Core → keine UI-Abhängigkeit
Die Auto-Sort-Logik ist vollständig von der Oberfläche getrennt.
Regelbasierte Sortier-Engine
Die Anwendung arbeitet nicht mit reinem BPM/Key-Sorting,
sondern mit einer strukturellen Regelhierarchie:
Strong Favorite Chains (blockierend, nicht trennbar)
Party Anchors (phasenpriorisiert)
Konfliktmanagement (konfigurierbar)
Energiephasen-Modellierung
Die Engine behandelt Strong Chains als atomare Blöcke, um strukturelle Integrität zu garantieren.
Strukturmodell (Konzeptuell)
Die Playlist kann in folgende Phasen strukturiert werden:

Warm-up → Build → Peak → Post-Peak → Outro
Songs oder Song-Blöcke können explizit bestimmten Phasen zugewiesen werden.
Die vollständige produktive Sortierlogik bleibt privat.

Beispiel: Strong Chain Verarbeitung (Konzeptuell)
Python
Code kopieren
if chain.strength == "strong":
    treat_as_atomic_block(chain.songs)
Strong Chains werden als untrennbare Einheiten behandelt
und während der Sortierung nicht fragmentiert.
Projektziel
Dieses Repository dient als:
Technisches Architektur-Showcase
Demonstration einer regelbasierten Sortier-Engine
Studienbegleitendes Entwicklungsprojekt
Grundlage für mögliche DJ-Software-Integration
Demonstration modularer Python-Desktop-Architektur

Status

Aktueller Stand:

CSV-Import implementiert
Strong Chains funktionsfähig
Party Anchors integriert
Konflikterkennung implementiert
Grundlegende Phasenstruktur implementiert
Modulare Projektstruktur etabliert
Git-Versionierung eingerichtet
Weitere Features werden iterativ ergänzt.
Roadmap (Auszug)
Erweiterte BPM- und Tonart-Integration
Konfigurierbare Konfliktstrategien
Tab-Locking mit granularer Steuerung
DJ-Software-Integration (API-basiert, sofern verfügbar)
CSV-Export
Mehrsprachigkeit
Erweiterte Energie-Modellierung
Optional KI-basierte Übergangsbewertung (Langfristvision)

Hinweis

Dieses Repository stellt eine reduzierte Showcase-Version dar.
Die vollständige Sortierlogik, detaillierte Konfliktalgorithmen sowie produktionsnahe Erweiterungen sind nicht öffentlich zugänglich.