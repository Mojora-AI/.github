# Engineering Notes · Nachvollziehbare KI-Systeme

[← Firmenprofil](https://github.com/Mojora-AI)

Wie lässt sich ein Sprachmodell in einen betrieblichen Prozess integrieren, ohne das Modell zur alleinigen Entscheidungsinstanz zu machen? Die folgenden Diagramme zeigen **didaktische Referenzarchitekturen**, keine Offenlegung interner Implementierungen oder Behauptung, dass jede gezeigte Komponente in jedem Produkt bereits verfügbar ist.

## 1. Dokumente und Wissenssysteme

```mermaid
flowchart LR
    A["Autorisierte Dokumente"] --> B["Extraktion / OCR"]
    B --> C["Index & Metadaten"]
    Q["Benutzerfrage"] --> D["Berechtigte Suche"]
    C --> D
    D --> E["Relevante Fundstellen"]
    E --> F["Antwortentwurf"]
    F --> G["Quellen- und Konsistenzprüfung"]
    G --> H["Antwort mit Beleg oder Unsicherheit"]
```

Retrieval-Augmented Generation (RAG) kombiniert das Sprachmodell mit externer Wissenssuche. Das allein garantiert jedoch keine richtige Antwort: Retrieval kann die falsche Fassung finden, Textabschnitte können ihren Kontext verlieren, und das Modell kann über sie hinausgehen.

**Prüffragen für ein Dokumentensystem**

- Findet das Retrieval die entscheidende Textstelle? (Recall@k)
- Entspricht jede wesentliche Aussage den gefundenen Belegen?
- Werden fehlende Quellen, unterschiedliche Fassungen oder Widersprüche deutlich gemacht?
- Bleiben die Berechtigungen auch bei Folgefragen, Suche und Vorschau erhalten?
- Werden Zahlen mit kontrollierbarer Rechenlogik verarbeitet, statt nur sprachlich geschätzt?

Grundlagen: [Lewis et al., Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020)](https://arxiv.org/abs/2005.11401).

## 2. Sprache und Besprechungen

```mermaid
flowchart TD
    A["Informierte Besprechungsteilnahme"] --> B["Freigegebener Audiostream"]
    B --> C["Spracherkennung"]
    C --> D["Transkript"]
    D --> E["Vorschläge: Entscheidungen / Aufgaben / offene Punkte"]
    E --> F["Menschliche Prüfung"]
    F --> G["Freigegebenes Protokoll"]
```

Spracherkennung und Informationsextraktion sind unterschiedliche Probleme. Ein sprachlich gut lesbares Protokoll kann trotzdem Namen, Zuständigkeiten oder Fristen falsch wiedergeben. Neben Word Error Rate (WER) sind deshalb Ereignisgenauigkeit, Sprecherzuordnung und Faktentreue zu prüfen. Für eine Prüfung müssen echte Freigaben und Datenschutzanforderungen berücksichtigt werden.

Grundlagen: [Radford et al., Robust Speech Recognition via Large-Scale Weak Supervision (2022)](https://arxiv.org/abs/2212.04356).

## 3. Strukturierte Geschäftsprozesse

Ein generatives Modell ist gut geeignet, Freitext zu verstehen oder Vorschläge zu machen. Für Kalkulationen, Rechnungsbeträge oder verbindliche Geschäftsaktionen eignen sich überprüfbare Regeln und explizite Zustandsübergänge.

| Aufgabe | Sinnvolles Prinzip |
| --- | --- |
| Beleg oder Vertragsabschnitt erkennen | KI-Vorschlag mit Originalbeleg |
| Betrag und Frist berechnen | Deterministische Berechnung mit Einheiten und Regeln |
| Uneindeutige Zuordnung | Rückfrage oder Prüfliste |
| Verbindlichen Vorgang auslösen | Rechteprüfung und bewusste Freigabe |
| Fehler nachstellen | Reproduzierbarer Test mit bekannten Sollwerten |

## 4. Qualität ist messbar

Ein sauberer Test unterscheidet technische Funktion von fachlicher Ergebnisqualität. Ein erfolgreiches API-Resultat beweist nicht, dass die Antwort fachlich zutrifft. Ein sinnvolles Prüfkonzept umfasst Referenzfälle, Grenzfälle, Berechtigungstests und Integrationstests. Bei Modellmessungen zusätzlich Hardware, Modellstand, Eingabe- und Ausgabebedingungen dokumentieren.

Lokale KI kann Datenschutz und Unabhängigkeit unterstützen; dieser Vorteil ersetzt weder sichere Berechtigungen noch Backups oder sorgfältige Evaluation.

---

Die öffentlich zugänglichen Lerninhalte und Produktvorstellungen finden Sie unter [mojora.ai/wissen](https://mojora.ai/wissen) und [mojora.ai](https://mojora.ai).
