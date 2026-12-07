# Philosophy of Language – Simon Cushing – Transkripte

Automatische Transkripte der YouTube-Playlist
[Philosophy of Language](https://www.youtube.com/playlist?list=PLu5tL9zNsc2B0OF4hp5jIt099u0EfCta7) (Kanal Simon Cushing):
Vorlesungsreihe *Philosophy of Language* von Simon Cushing (Frege, Russell, Donnellan, Quine, der späte Wittgenstein u. a.), auf Englisch.

- **9 Vorträge, rund 7.3 Stunden Audio (vollständig)**
- Transkribiert mit faster-whisper **large-v3** (Englisch), Dezember 2026
- Nur für den privaten Gebrauch. Die Rechte an den Vorträgen liegen beim Sprecher bzw. Kanal.

## Aufbau

| Pfad | Inhalt |
|---|---|
| [INHALT.md](INHALT.md) | Alle Vorlesungen in Playlist-Reihenfolge, mit Links zu Text und Video |
| [vortraege/](vortraege/) | **Eine Datei pro Vorlesung**, `vortraege/<nr>-….md`. Durchsuchbar mit der GitHub-Suche. |
| [lesen/](lesen/) | Dieselben Texte in Sammeldateien zu je 10 Vorlesungen zum Durchlesen |
| [rohdaten/](rohdaten/) | Unveränderte Whisper-Ausgabe (JSON) mit Segment- und Wortzeiten |
| [werkzeuge/](werkzeuge/) | `whisper_modal.py` (Transkriptionsskript für Modal) und `repo-reihe.py` (erzeugt das Repo aus den Rohdaten) |
| [vortraege.json](vortraege.json) | Maschinenlesbare Liste: Nr., Titel, Video-ID, Dauer, Datei, Rohdaten |
| [CLAUDE.md](CLAUDE.md) | Hinweise für Claude, wie Fragen zur Reihe beantwortet werden sollen |

Jeder Absatz beginnt mit einem Zeitstempel, der direkt zur Stelle im YouTube-Video springt.
Die Dateinummer ist die Playlist-Position.

## Entstehung

- Audio: yt-dlp, `-x --audio-format mp3 --audio-quality 5`
- Transkription: faster-whisper, Modell large-v3, `compute_type="float16"`, auf Modal (modal.com) mit NVIDIA L4, bis zu 10 GPUs parallel
- Parameter: `language="en"`, `beam_size=5`, `word_timestamps=True`, `condition_on_previous_text=False`,
  `vad_filter=False`, kein `initial_prompt`, `temperature` Standard
- Absätze: Umbruch ab 60 s nach einem Satzende (`.?!`), spätestens nach 120 s.

## Hinweise zur Qualität

- Automatisch erzeugt, nicht korrekturgelesen. Namen, Fachbegriffe und Zitate
  sind gelegentlich fehlerhaft geschrieben.
- Automatisch geprüft: Wörter pro Minute, Lücken, `avg_logprob`, erfundene Schlusszeilen, Wiederholungen.
  Es wurde nichts angehört.
