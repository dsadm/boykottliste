# Boykottliste

Liste von Konzernen, Marken und Werken für die App **Boykott-Scanner**.
Die App lädt [`boycott.json`](boycott.json) höchstens einmal täglich von hier:

```
https://raw.githubusercontent.com/dsadm/boykottliste/main/boycott.json
```

## Format

```json
{
  "version": 1,
  "companies": [
    {
      "id": "eindeutige-id",
      "name": "Name des Konzerns",
      "reason": "Sachlicher Grund: was, wann, laut wem.",
      "sourceUrl": "https://link-zur-quelle.example",
      "brands": ["Marke A", "Marke B"],
      "plantCodes": ["DE BY 718 EG"]
    }
  ]
}
```

- **`version`**: Bei jeder Änderung **um 1 erhöhen**. Die App übernimmt die Liste nur, wenn die Version höher ist als ihr Stand.
- **`id`**: Bleibt für einen Konzern dauerhaft gleich (Fehltreffer in der App hängen daran).
- **`brands`** / **`plantCodes`**: So geschrieben, wie sie auf der Verpackung stehen. Groß-/Kleinschreibung und Umlaute spielen keine Rolle.
- **`sourceUrl`**: Nur `https://`- oder `http://`-Links.

## Grundsätze

Einträge nur mit **belegbarem, sachlichem Grund und Quelle**: Was hat das Unternehmen bzw. die Eigentümerin oder der Eigentümer nachweislich getan oder gesagt? Keine pauschalen Etiketten.
Werkskennzeichen nur eintragen, wenn das Werk dem Konzern gehört, nicht bei reinen Auftragsherstellern.