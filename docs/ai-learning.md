# AI Learning · Von neuronalen Netzen zu modernen Sprachmodellen

[← Firmenprofil](https://github.com/Mojora-AI)

Ein Lernpfad für Studierende, Entwicklerinnen und Entwickler. Die interaktiven Modelle auf mojora.ai veranschaulichen den Informationsfluss. Sie sind vereinfachte didaktische Darstellungen, keine vollständigen Trainingsumgebungen.

| Architektur | Kernidee | Interaktiv lernen |
| --- | --- | --- |
| MLP | Abbildung von Eingaben durch gewichtete Schichten und nichtlineare Aktivierungen | [Neuronales Netz](https://mojora.ai/wissen/ki-architekturen-3d/neuronales-netz) |
| CNN | Erkennung lokaler Muster durch lernbare Filter und geteilte Gewichte | [CNN](https://mojora.ai/wissen/ki-architekturen-3d/cnn) |
| RNN | Ein rekurrenter Zustand verarbeitet eine Sequenz Schritt für Schritt | [RNN](https://mojora.ai/wissen/ki-architekturen-3d/rnn) |
| LSTM | Gesteuerter Informationsfluss über Gedächtniszelle und Gates | [LSTM](https://mojora.ai/wissen/ki-architekturen-3d/lstm) |
| Transformer | Kontextabhängige Repräsentationen mit Attention | [Transformer](https://mojora.ai/wissen/ki-architekturen-3d) |
| xLSTM | Weiterentwicklung der LSTM-Familie | [Forschungsbeitrag](https://mojora.ai/wissen/aktuell/wissensbeitrag-xlstm-das-lstm-neu-gedacht) |

## 1. Vom einzelnen Neuron zur Sequenz

Eine vollständig verbundene Schicht berechnet eine affine Transformation mit anschließender Aktivierung:

$$
h = \sigma(Wx+b)
$$

Bei Bilddaten lässt sich die räumliche Struktur durch Faltungsfilter nutzen. Bei Sequenzdaten modellieren RNNs einen zeitabhängigen Zustand; LSTMs ergänzen Mechanismen, die den Informationsfluss über viele Schritte steuern.

**Übung:** Vergleichen Sie, wie ein MLP, ein CNN und ein RNN dieselbe Eingabestruktur verarbeiten würden. Welche Annahmen über die Daten bringt jede Architektur mit?

## 2. Self-Attention im Transformer

Eine zentrale Rechenoperation des klassischen Transformers ist scaled dot-product attention:

$$
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V
$$

Die Queries bestimmen, welche Kontextinformationen gesucht werden, die Keys helfen bei ihrer Gewichtung, und die Values liefern die gewichteten Inhalte. Mehrere Attention-Köpfe können unterschiedliche Repräsentationen erlernen. Die Gewichte zeigen Rechenbeziehungen, sind aber nicht automatisch eine vollständige Erklärung der Modellentscheidung.

**Übung:** Untersuchen Sie, wie sich eine veränderte Eingabesequenz auf die Attention-Matrix auswirkt. Vergleichen Sie außerdem den Aufwand vollständiger Self-Attention für kurze und lange Sequenzen.

Originalarbeit: [Vaswani et al., Attention Is All You Need, NeurIPS 2017](https://papers.nips.cc/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html).

## 3. Vom Sprachmodell zur Unternehmensanwendung

Ein Modell kennt nicht automatisch die aktuelle Firmenrichtlinie oder den richtigen Vertragsstand. Dafür braucht eine Anwendung kontrollierte Datenquellen, Suchverfahren, Werkzeuge und eigene Prüfmechanismen.

**Übung:** Stellen Sie zwei fiktive Dokumente mit widersprüchlichen Fristen bereit. Entwerfen Sie je eine Frage, bei der ein System die richtige Fundstelle finden muss, und eine, bei der es einen Widerspruch melden sollte.

Weiterführend: [Engineering Notes](engineering.md) · [KI-Geschichte](https://mojora.ai/wissen/geschichte-der-ki) · [KI in der Praxis](https://mojora.ai/wissen/praxis).

---

Mojora AI · Angewandte KI, Software Engineering und Wissensvermittlung · [mojora.ai](https://mojora.ai)
