# Boykottliste

Liste von Konzernen, Marken und Werken für die App **Boykott-Scanner**.
Die App lädt [`boycott.json`](boycott.json) höchstens einmal täglich von hier:

```
https://raw.githubusercontent.com/dsadm/boykottliste/main/boycott.json
```

> **Hinweis:** Die Liste gibt die Einschätzung ihrer Herausgeber wieder und beruht auf den jeweils genannten Quellen. Alle Angaben ohne Gewähr. Fehler, veraltete Angaben oder Fehltreffer bitte über **[Issues](../../issues)** melden; Hinweise werden zeitnah geprüft und korrigiert.

## Format

```json
{
  "version": 2,
  "companies": [
    {
      "id": "eindeutige-id",
      "name": "Name des Konzerns",
      "reason": "Sachlicher Grund: was, wann, laut wem.",
      "sources": [
        { "label": "Medium (Datum): Titel", "url": "https://link-zur-quelle.example" }
      ],
      "sourceCheckedAt": "2026-11-29",
      "brands": ["Eindeutige Marke A", "Eindeutige Marke B"],
      "ambiguousBrands": ["Allerweltsname"],
      "barcodePrefixes": ["4025500"],
      "plantCodes": ["DE BY 718 EG"]
    }
  ]
}
```

- **`version`**: Bei jeder Änderung **um 1 erhöhen**. Die App übernimmt die Liste nur, wenn die Version höher ist als ihr Stand.
- **`id`**: Bleibt für einen Konzern dauerhaft gleich (Fehltreffer in der App hängen daran).
- **`reason`**: Jeder Satz muss durch eine der `sources` belegt sein.
- **`sources`**: Eine oder mehrere Quellen, nur `https://`-Links. Am besten zusätzlich im [Webarchiv](https://web.archive.org/) sichern.
- **`sourceCheckedAt`**: Datum, an dem die Quellen zuletzt geprüft wurden (`JJJJ-MM-TT`).
- **`brands`**: Eindeutige Markennamen, so wie sie auf der Verpackung stehen. Groß-/Kleinschreibung und Umlaute spielen keine Rolle.
- **`ambiguousBrands`**: Namen, die auch andere Firmen tragen (z. B. „Müller“). Sie zählen **nur**, wenn der Barcode mit einer der `barcodePrefixes` beginnt.
- **`barcodePrefixes`**: Hersteller-Nummern am Anfang des EAN-Barcodes, die nachweislich zum Konzern gehören.
- **`plantCodes`**: Identitätskennzeichen (das Oval auf der Packung) von Werken, die dem Konzern gehören, nicht von reinen Auftragsherstellern.

## Grundsätze

- Nur **belegbare Tatsachen mit Quelle**: Was hat das Unternehmen bzw. die Eigentümerin oder der Eigentümer nachweislich getan oder gesagt?
- **Sachlich formulieren**, keine pauschalen Etiketten oder Werturteile über Personen.
- **Fehltreffer vermeiden**: lieber eine Marke weniger als eine falsche Zuordnung.
- Hinweise auf Fehler werden zeitnah geprüft; falsche Angaben werden korrigiert oder entfernt.