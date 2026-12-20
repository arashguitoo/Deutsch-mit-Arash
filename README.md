# 🇩🇪 Lern Deutsch mit Arash

**Deutsch A1 für Persischsprachige – Lernpfad mit Codes, Duell, Live-Raum und Lehrer-Konsole**
ساخته شده برای فارسی‌زبانانی که آلمانی یاد می‌گیرند

---

## 📁 Dateien

```
/
├── index.html      ← Lern-App (Lernpfad, Duell, Live-Raum, Rangliste)
├── konsole.html    ← Lehrer-Konsole (Login wie Liga-Konsole)
├── index2.html     ← Glossar (eigenständige Seite)
└── README.md
```

## 🚉 Aufbau

**Lernpfad – 26 Stationen in 4 Teilen**
- **Teil 1 · Erste Schritte (A1):** Lesen & Aussprache · Präsens · Personalpronomen · Artikel · Satzbau
- **Teil 2 · Mein Alltag (A1):** Akkusativ · Akkusativpronomen · Possessivpronomen · Modalverben · Einkaufen · Trennbare Verben · Imperativ · Uhrzeit & Termine · Unterwegs (nach, zu, in)
- **Teil 3 · Über gestern sprechen:** war & hatte · Perfekt · wollte, musste, konnte
- **Teil 4 · Mehr sagen (A2):** Dativ · mir, dir, ihm · Wem? + Was? · Wo? oder Wohin? · stehen – stellen · welcher? & etwas/nichts/alles · Höflich bitten · weil · dass

Jede Station: Erklärung (Persisch) → Wörter (Paare) → Üben → Sätze bauen → Profi-Runde → Hausaufgabe mit Zertifikat.
Stufe **Basis**: Profi-Runde freiwillig. Stufe **Profi**: Profi-Runde Pflicht, schwerere Fragen in Duell und Live-Raum.

**Wortschatz – 19 Themen (16 × A1, 3 × A2), 469 Wörter** mit Spielen: Karten, Paare, Quiz (beide Richtungen), der/die/das, Schreiben. Ein Wort gilt als „sicher“, wenn es zweimal richtig beantwortet wurde.

**Grammatik** – Spickzettel aller Themen mit Suche, Kurzregel auf Persisch, Beispiel und ganzer Erklärung.

## 🌍 Sprachen

Erklärungen, Übersetzungen, Tipps, Wortschatz und Oberfläche gibt es auf **Persisch, Arabisch, Italienisch und Russisch**.
Die Sprache legst du in der Konsole pro Person fest (beim Anlegen oder später in der Liste). Gäste wählen sie auf der Startseite.
Persisch steckt direkt in `index.html`, die anderen Sprachen in `lang/ar.js`, `lang/it.js`, `lang/ru.js` (werden nur bei Bedarf geladen).

## 🔑 Codes & Daten

- Personen und Codes werden in `konsole.html` angelegt (Tab „Codes“).
- Firebase-Projekt `lern-deutsch-arash`, Bereich `lernpfad/`: `members`, `points`, `progress`, `best`, `vocab`, `log`, `seen`, `rooms`.
- Ohne Code kann man als Gast üben (nur lokal gespeichert). Alter Fortschritt aus der früheren Version wird beim ersten Öffnen übernommen.

## ➕ Neue Station hinzufügen

In `index.html` ein Stations-Objekt ergänzen (Format: `explain`, `match`, `practice`, `build`, `hw`, optional `plus`) und die `id` im passenden Teil (`T.t1` … `T.t4`) eintragen. Die Konsole enthält eine Stations- und Wortschatzliste (`const STATIONS`, `const VOCSETS`) – dort ebenfalls ergänzen.

## 🚫 Projektregeln

- **Niemals** die Flagge der Islamischen Republik verwenden
- Alle Erklärungen **auf Persisch**, keine arabischen Vokalzeichen als Aussprachehilfe
- Kein externes CSS/JS-Framework – alles inline (außer Firebase)

## 👨‍💻 Entwickler

**Arash Guitoo**
