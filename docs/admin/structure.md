# Struktur in DIMAG

Die Spalte `structure` eines Archivs sagt, wie INGE in DIMAG ablegt.

`legacy` (alte Struktur): alle F eines Jahres in einer R `{slug}-Jahr-{YYYY}` unter dem O `parent_aid`.

`delivery` (Struktur je Ablieferung):

```
S  Archiv                                    archive_aid, unverändert
└─ S  {slug}-ablieferungen                   parent_aid zeigt hierher
   └─ S  {slug}-ablieferungen-{YYYY}         eine je Jahr der Ablieferung
      ├─ O  {slug}-ablieferung-{sip_id}      eine je Ablieferung (Importlauf in Anton)
      │  └─ R  {slug}-ablieferung-{sip_id}-r1
      │     └─ F  {slug}-media-{id}          auch die Ablieferungsbeschreibung (role delivery_metadata)
      └─ O  {slug}-media-{id}-o              eine je Einzelupload (ohne sip_id)
         └─ R  {slug}-media-{id}-r1
            └─ F  {slug}-media-{id}
```

Die AIDs bildet `App\Services\DimagStructure` aus dem Slug; die F behalten ihre AID beim Umbau. Mit jedem Ingest schickt INGE die Eltern (S, O, R) in derselben Steuerdatei mit; DIMAG legt an, was fehlt, und der Entstehungszeitraum der Ablieferung wächst mit. Beim Löschen einer Ablieferung oder einer einzelnen Datei löscht INGE auch R und O, sobald sie leer sind; ein O mit einer weiteren R (etwa einer migrierten Fassung) bleibt stehen und wird in der Antwort gemeldet. S löscht ein Rollback nie.

Titel, Entstehungszeitraum, Archivaliengattung und Signaturanteil neuer Objekte kommen aus `config/inge.php` (`inge.dimag.object_defaults`) und lassen sich je Archiv überschreiben (`inge:add-archive --o_date_range= --o_record_type= --o_title_delivery= --o_title_single=`, Spalte `signatur_parts`):

| Wert | Vorgabe Ablieferung | Vorgabe Einzelupload |
|---|---|---|
| Titel | `Ablieferung {delivery_id}, {date}` | `Einzelupload {original_filename}, {date}` |
| Entstehungszeitraum | `ingest_run`: erster bis letzter Ingest des Laufs | Datum des Uploads |
| Archivaliengattung | `Dateisammlung` | `Dateisammlung` |
| Signaturanteil | `{delivery_id}` (S: `ablieferungen`, `{YYYY}`) | `{medium_id}` |

`{date}` ist der erste Ingest der Ablieferung (`d.m.Y`).

`{delivery_id}` ist die Kennung, die das AIS beim Ingest mit `delivery_identifier` schickt (Anton: `IMPORT-{YYYY}-{NNN}`, zum Beispiel `IMPORT-2026-009`). INGE hält sie am O der Ablieferung fest, damit jeder weitere Ingest denselben Titel bildet. Ohne Kennung steht dort die `sip_id`. Auch die Ablieferungsbeschreibung heisst `Ablieferungsmetadaten {delivery_id}`. Die AID enthält weiterhin die `sip_id`. Lückenlos ist die Zählung nicht garantiert: Auch ein gescheiterter oder abgebrochener Import in Anton verbraucht eine Kennung.

Eine geänderte Vorgabe wirkt auf neue Ingests; bestehende O behalten ihre Werte bis zum nächsten Ingest in sie oder bis [`inge:retitle-deliveries`](commands.md#ingeretitle-deliveries). Jede Änderung an einem abgeschlossenen O legt in DIMAG eine Version des O an. Die Strukturnavigation von DIMAG zeigt sie als eigene Zeile mit dem alten Titel und dem Zusatz «(V1)».

Ein Archiv kommt mit `inge:restructure` von `legacy` nach `delivery` (siehe [Command Line](commands.md#ingerestructure)). Das Register `dimag_objects` hält Typ, pid, Status und Rolle jedes Objekts im Teilbaum des Archivs; `inge:inventory` und `GET /dimag-inventory` füllen es.
