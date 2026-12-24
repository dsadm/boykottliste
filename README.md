# Boykottliste

Liste von Konzernen, Marken und Werken für die App **Ohne mich** (bis Version 1.14: „Boykott-Scanner“).
Die App lädt [`boycott.json`](boycott.json) höchstens einmal täglich von hier:

```
https://raw.githubusercontent.com/dsadm/boykottliste/main/boycott.json
```

> **Hinweis:** Die Liste gibt die Einschätzung ihrer Herausgeber wieder und beruht auf den jeweils genannten Quellen. Alle Angaben ohne Gewähr. Fehler, veraltete Angaben oder Fehltreffer bitte über **[Issues](../../issues)** melden; Hinweise werden zeitnah geprüft und korrigiert.

## Fehler melden

Am einfachsten direkt aus der App: Bei einem Treffer und in der Boykottliste gibt es **„Fehler melden“**.
Das öffnet ein neues Issue, in dem Eintrag, Produkt und Barcode schon eingetragen sind.
Es fehlt dann nur noch, was falsch ist, am besten mit Quelle.

## Format

```json
{
  "version": 4,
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

**Pflicht** sind `id`, `name`, `reason` und mindestens eine Marke (`brands` oder `ambiguousBrands`) oder ein Werk (`plantCodes`).
Einträge ohne Name, Grund oder Marke/Werk überspringt die App stillschweigend. Fehlt eine `id`, lehnt sie die ganze Liste ab.

- **`version`**: Bei jeder Änderung **um 1 erhöhen**. Die App übernimmt die Liste nur, wenn die Version höher ist als ihr Stand.
- **`id`**: Bleibt für einen Konzern dauerhaft gleich (Fehltreffer in der App hängen daran). Nur Buchstaben, Ziffern, `.`, `_` und `-`; nicht mit `user-` beginnen (das ist für eigene Einträge in der App reserviert, solche Einträge werden ignoriert).
- **`reason`**: Jeder Satz muss durch eine der `sources` belegt sein.
- **`sources`**: Eine oder mehrere Quellen, nur `https://`-Links. Am besten zusätzlich im [Webarchiv](https://web.archive.org/) sichern.
- **`sourceUrl`**: Optional, älteres Feld mit einem einzelnen Link. Fehlt es, nimmt die App die erste der `sources`.
- **`sourceCheckedAt`**: Datum, an dem die Quellen zuletzt geprüft wurden (`JJJJ-MM-TT`). Die App zeigt es als „Quellen geprüft am …“.
- **`brands`**: Eindeutige Markennamen, so wie sie auf der Verpackung stehen. Groß-/Kleinschreibung und Umlaute spielen keine Rolle.
- **`ambiguousBrands`**: Namen, die auch andere Firmen tragen (z. B. „Müller“). Sie zählen **nur**, wenn der Barcode mit einer der `barcodePrefixes` beginnt.
- **`barcodePrefixes`**: Hersteller-Nummern am Anfang des EAN-Barcodes (3 bis 12 Ziffern), die nachweislich zum Konzern gehören.
- **`plantCodes`**: Identitätskennzeichen (das Oval auf der Packung) von Werken, die dem Konzern gehören, nicht von reinen Auftragsherstellern.

### Obergrenzen

Was darüber hinausgeht, schneidet die App ab oder lehnt die Liste ab:

| Was | Höchstens |
|---|---|
| Datei | 1 MB |
| Konzerne | 5.000 |
| Marken pro Konzern (`brands` + `ambiguousBrands`) | 300 |
| Werke pro Konzern | 50 |
| Barcode-Präfixe pro Konzern | 20 |
| Quellen pro Konzern | 10 |
| `name` / Quellen-`label` | 200 Zeichen |
| `reason` | 3.000 Zeichen |
| Marke / Werkskennzeichen | 100 Zeichen |

## Änderungen veröffentlichen

1. `boycott.json` bearbeiten und `version` um 1 erhöhen.
2. Prüfen, dass die Datei gültiges JSON ist (z. B. `python -m json.tool boycott.json`).
3. Committen und pushen. Die App holt die neue Version beim nächsten Start, sofern ihre letzte Prüfung mindestens einen Tag her ist; sofort geht es in der App über *Boykottliste → ⋮ → Listen-Quelle → Jetzt aktualisieren*.

Die App bringt außerdem eine Kopie der Liste mit, die ohne Netz und beim ersten Start gilt. Sie wird bei einem neuen Release der App auf den Stand dieses Repositorys gebracht.

## Grundsätze

- Nur **belegbare Tatsachen mit Quelle**: Was hat das Unternehmen bzw. die Eigentümerin oder der Eigentümer nachweislich getan oder gesagt?
- **Sachlich formulieren**, keine pauschalen Etiketten oder Werturteile über Personen.
- **Fehltreffer vermeiden**: lieber eine Marke weniger als eine falsche Zuordnung.
- Hinweise auf Fehler werden zeitnah geprüft; falsche Angaben werden korrigiert oder entfernt.
