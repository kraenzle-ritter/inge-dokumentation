!!swagger openapi.yml!!

## Inventar des Archivs

```
GET /dimag-inventory?slug={slug}
```

Gibt den DIMAG-Teilbaum des Archivs als flache JSON-Liste zurück: die Archiv-S und jedes Objekt darunter, alte und neue Struktur in einer Antwort. Der Token muss zum Archiv `slug` gehören (sonst 403).

```json
[
  {"aid": "{slug}-ablieferung-14", "type": "O", "pid": "{slug}-ablieferungen-2025", "status": 20},
  {"aid": "{slug}-media-2", "type": "F", "pid": "{slug}-ablieferung-14-r1", "status": 20},
  {"aid": "migriert-1", "type": "R", "pid": "{slug}-ablieferung-14", "status": 20, "title": "PDF/A", "changed_at": "2027-01-15 10:12:00"},
  {"aid": "migriert-1-f1", "type": "F", "pid": "migriert-1", "status": 20, "filename": "a.pdf", "md5": "…"}
]
```

Jedes Objekt hat `aid`, `type`, `pid` und `status`. R, die nicht INGE angelegt hat (etwa migrierte Fassungen), tragen zusätzlich `title` und `changed_at`, ihre F `filename` und `md5`. Welche AIDs vorkommen, bestimmt DIMAG (`getObjectsChangedSince`): Was INGE führt, DIMAG aber nicht listet, fehlt in der Antwort. Typ, pid und Status kommen aus dem Register; nur unbekannte und seit dem letzten Inventar geänderte Objekte liest INGE mit `exportDoc` nach. Sind es mehr als `INGE_INVENTORY_FULL_READ_FROM` (Vorgabe 20), etwa nach einem Umbau, liest INGE den ganzen Teilbaum in einem Aufruf. Kann INGE einen Wert nicht bestimmen oder scheitert SOAP, kommt 502 ohne Liste; eine Teilantwort gibt es nicht.
