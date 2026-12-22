# INGE Commands

## Übersicht

| Befehl | Beschreibung |
|--------|--------------|
| `inge:sync` | INGE-Datenbank mit DIMAG synchronisieren |
| `inge:add-archive` | Neues Archiv anlegen oder aktualisieren |
| `inge:add-user` | Neuen Benutzer anlegen oder aktualisieren |
| `inge:set-access-token` | API-Token für Benutzer erstellen |
| `inge:status` | Status-Abfrage durchführen |
| `inge:inventory` | DIMAG-Teilbaum eines Archivs ins Register lesen (Inventar) |
| `inge:restructure` | Archiv in DIMAG umbauen: ein O je Ablieferung bzw. Einzelupload |
| `inge:retitle-deliveries` | Titel und Signaturanteil der Ablieferungs-O auf die Kennung der Ablieferung umstellen |
| `loadxml:test-file` | LoadXML-Testdatei für Archiv erstellen |

---

## inge:sync

`--prune-missing` (mit `--archive=`) listet die Zeilen in `files`, deren AID DIMAG nicht führt, und entfernt sie ohne `--dry-run` mit einem Eintrag «Missing in DIMAG» in `storage/deleted`. Ruft keine schreibende SOAP-Methode auf. Nur nach Freigabe durch das Archiv ausführen.

Synchronisiert die INGE-Datenbank mit DIMAG. Kann einzelne AIDs oder alle AIDs eines Archivs synchronisieren.

### Verwendung

```bash
# Hilfe anzeigen
php artisan inge:sync --archive=opfikon

# Einzelne AID synchronisieren (ruft finalize() auf)
php artisan inge:sync --archive=opfikon --aid=opfikon-media-445

# AID manuell auf Status setzen (ohne DIMAG-Abfrage)
php artisan inge:sync --archive=opfikon --aid=opfikon-media-445 --status=20

# Alle AIDs mit DIMAG synchronisieren
php artisan inge:sync --archive=opfikon --all

# Fehlende AIDs aus DIMAG importieren
php artisan inge:sync --archive=opfikon --import-missing

# Vorschau ohne Änderungen
php artisan inge:sync --archive=opfikon --all --dry-run

# Verbose Output für Debugging
php artisan inge:sync --archive=opfikon --aid=opfikon-media-445 -vv
```

### Optionen

| Option | Beschreibung |
|--------|--------------|
| `--archive=<slug>` | **Pflicht.** Archiv-Slug (z.B. opfikon) |
| `--aid=<aid>` | Einzelne AID synchronisieren |
| `--status=<code>` | Status manuell setzen (mit --aid) |
| `--all` | Alle AIDs des Archivs synchronisieren |
| `--import-missing` | AIDs aus DIMAG importieren die nicht in INGE sind |
| `--since=<Y-m-d>` | Für --import-missing: nur AIDs seit Datum |
| `--prune-missing` | Zeilen in `files` entfernen, deren AID DIMAG nicht listet (Status 20 ohne Gegenstück in DIMAG). Nur nach Freigabe, zuerst mit `--dry-run`; die entfernten Zeilen legt der Befehl als Beleg unter `storage/deleted/` ab. Nötig, wenn `/delete` scheitert, weil DIMAG die AID nicht kennt. |
| `--dry-run` | Zeigt was passieren würde ohne Änderungen |
| `-v` / `-vv` | Verbose / Very Verbose Output |

### Was passiert bei --aid?

1. Prüft ob AID in DIMAG existiert (`exportDoc`)
2. Ruft `finalize($aid)` auf → setzt Status auf 20 in DIMAG
3. Speichert in `files`-Tabelle
4. Erstellt `imports`-Eintrag (Audit-Log)

### Status-Codes

| Code | Bedeutung |
|------|-----------|
| 10 | In Bearbeitung |
| 20 | Abgeschlossen |
| 30 | Zu löschen |
| 40 | Primärdaten gelöscht |
| 50 | Vollständig gelöscht |

---

## inge:add-archive

Erstellt ein neues Archiv oder aktualisiert ein bestehendes.

### Verwendung

```bash
php artisan inge:add-archive \
  --slug=opfikon \
  --name="Gemeindearchiv Opfikon" \
  --ais_url="https://opfikon.anton.ji.ktzh.ch" \
  --soap_url="https://dimaggem.ji.ktzh.ch/soap/webservice_3_5_0.php" \
  --soap_username="username" \
  --soap_password="password" \
  --sftp_address="dimaggem.ji.ktzh.ch" \
  --sftp_port=22 \
  --sftp_username="sftp_user" \
  --sftp_password="sftp_pass" \
  --sftp_path="/Import" \
  --import_successful_url="https://opfikon.anton.ji.ktzh.ch/api/ingest/confirm/[aid]" \
  --import_failed_url="https://opfikon.anton.ji.ktzh.ch/api/ingest/failed/[aid]" \
  --parent_aid="opfikon" \
  --sip_url="https://opfikon.anton.ji.ktzh.ch/api/sip" \
  --api_token="your-api-token"
```

Für Archive mit Struktur `delivery` setzen `--o_date_range`, `--o_record_type`, `--o_title_delivery` und `--o_title_single` die Werte neuer O; leer gilt die Vorgabe aus `config/inge.php` (siehe [Struktur in DIMAG](structure.md)).

---

## inge:add-user

Erstellt einen neuen Benutzer oder aktualisiert einen bestehenden (identifiziert via E-Mail).

### Verwendung

```bash
php artisan inge:add-user \
  --name="Max Mustermann" \
  --email="max@example.com" \
  --password="sicheresPasswort123" \
  --role=admin \
  --archive-slug=opfikon
```

### Optionen

| Option | Beschreibung |
|--------|--------------|
| `--name` | Name des Benutzers |
| `--email` | **Pflicht.** E-Mail (dient als Identifier) |
| `--password` | **Pflicht.** Passwort (min. 8 Zeichen) |
| `--role` | Rolle: `superadmin`, `admin`, `user` |
| `--archive-slug` | Archiv-Zuordnung |

---

## inge:set-access-token

Erstellt einen neuen API-Token für einen Benutzer (für Sanctum-Authentifizierung).

### Verwendung

```bash
php artisan inge:set-access-token --email=max@example.com

# Mit Token-Name
php artisan inge:set-access-token --email=max@example.com --token-name="AIS Integration"
```

---

## inge:status

Führt eine Status-Abfrage durch: SFTP, SOAP, Testimport in DIMAG (mit Löschung) und Verbindung zum AIS. Ohne `--user-id` wird jedes Archiv mit dessen Admin geprüft.

### Verwendung

```bash
php artisan inge:status                 # alle Archive
php artisan inge:status --user-id=1     # ein Benutzer bzw. dessen Archiv
php artisan inge:status --skip-ingest   # ohne Testimport (so im Deploy-Playbook)
```

Der Testimport braucht Schreibrecht in `storage/load-store/<slug>`. Gehört das Verzeichnis dem Webserver-Benutzer, geht von der Shell aus nur `--skip-ingest`. Den vollen Test macht Anton mit `php artisan inge:check-infrastructure --env=<slug>`.

---

## inge:inventory

Liest den DIMAG-Teilbaum eines Archivs wie `GET /dimag-inventory?slug=` und legt ihn im Register ab (`dimag_objects`, `files.pid`). Das Mitgliedsrecht kommt aus `getObjectsChangedSince`; gelesen werden nur unbekannte und seit dem letzten Inventar geänderte Objekte (`exportDoc`, nur Steuerdatei).

### Verwendung

```bash
php artisan inge:inventory --archive=<slug>          # nach dem Deploy einmal von Hand, vor Antons erstem Nachtlauf
php artisan inge:inventory --archive=<slug> --full   # ganzen Teilbaum neu lesen
```

Der erste Lauf bestimmt die Archiv-S (Elternobjekt des alten O `parent_aid`) und liest den ganzen Teilbaum. Objekte anderer Archive werden als `foreign` vermerkt und nicht wieder gelesen. Jeder `exportDoc` legt einen Export unter `Import/Export/` auf dem SFTP ab; INGE löscht ihn danach wieder (abschalten mit `INGE_DELETE_EXPORTS=false`).

---

## inge:restructure

Baut den Bestand eines Archivs von der alten Struktur (F unter Jahres-R unter `parent_aid`) in die Struktur je Ablieferung um: S Ablieferungen → S Jahr → O je Ablieferung bzw. Einzelupload → R → F. Die F behalten ihre AID. **Nur bei abgeschaltetem Anton-Mandanten** (Crons und Queue-Worker angehalten, `media:check` vorher und nachher von Hand).

### Verwendung

```bash
# in Anton: Zugehörigkeit der Medien zu Ablieferungen
php artisan media:dimag-deliveries --format=csv --env=<slug> > mapping.csv

php artisan inge:restructure --archive=<slug> --mapping=mapping.csv --dry-run   # Plan, ändert nichts
php artisan inge:restructure --archive=<slug> --mapping=mapping.csv             # Umbau (fragt nach dem Mandanten)
php artisan inge:restructure --archive=<slug> --resume=<run_id>                 # nach einem Abbruch fortsetzen
php artisan inge:restructure --archive=<slug> --resume=<run_id> --mapping=neu.csv  # fortsetzen mit korrigierten md5 aus Anton (zuerst mit --dry-run)
```

### Optionen

| Option | Bedeutung |
|---|---|
| `--mapping=` | CSV aus Anton; gelesen werden die Spalten `aid`, `sip_id` und, falls vorhanden, `md5sum` und `delivery_label` (Kennung der Ablieferung für Titel und Signaturanteil). Eine leere `sip_id` macht das Medium zum Einzelupload, auch wenn `files.sip_id` einen Wert hat. Pflicht. |
| `--without-mapping` | `files.sip_id` so nehmen, wie es ist (nur für Tests) |
| `--dry-run` | Inventar, Abweichungen und Plan ausgeben; DIMAG und INGE-Datenbank bleiben unverändert |
| `--resume=` | Lauf mit dieser Run-ID fortsetzen; erledigte Schritte werden übersprungen |
| `--keep-legacy` | geleerte Jahres-R und das alte O nicht löschen |
| `--verify-sample=n` | n Dateien mit Primärdaten exportieren und deren md5 nachrechnen |
| `--ignore-missing` | auch umbauen, wenn INGE Dateien führt, die DIMAG nicht kennt |
| `--force-unlock` | die Sperre eines abgeschossenen Laufs (`kill -9`, Neustart) aufheben; nach Ctrl-C oder `kill` gibt der Befehl sie selbst frei |

Ablauf: Vorbedingungen (Struktur `legacy`, Admin-Konto, SOAP und SFTP erreichbar, keine zweite Sperre), Inventar wie `GET /dimag-inventory`, Plan, neue S/O/R anlegen und abschliessen, jede F mit `moveObject` umhängen und danach pid und md5 prüfen, geleerte Altobjekte über Status 30/50 löschen, zuletzt `parent_aid` und `structure` umschalten. Weicht die md5 einer F in DIMAG von der im Mapping (sonst von der in INGE) ab, listet der Trockenlauf sie, und der Umbau beginnt gar nicht erst. Bricht ein Schritt ab, bleibt das Archiv auf `legacy`; der Befehl nennt die Run-ID für `--resume`. Listen und Plan liegen unter `storage/app/restructure/<slug>/<run_id>/` (`before.csv`, `plan.json`, `after.csv`, `summary.json`), die Schritte in der Tabelle `restructure_steps`.

---

## inge:retitle-deliveries

Stellt Titel und Signaturanteil der O je Ablieferung auf die Kennung der Ablieferung um (`{delivery_id}`, in Anton `IMPORT-{YYYY}-{NNN}`), etwa nachdem die Vorgaben in `config/inge.php` geändert wurden. Nur `titel` und `signatur-anteil` ändern sich; pid, Entstehungszeitraum und Archivaliengattung übernimmt der Befehl aus DIMAG. DIMAG legt für jedes geänderte O eine Version mit den alten Werten an. Einzelupload-O bleiben unberührt.

### Verwendung

```bash
# in Anton: Kennung je Ablieferung (Spalte delivery_label)
php artisan media:dimag-deliveries --format=csv --env=<slug> > mapping.csv

php artisan inge:retitle-deliveries --archive=<slug> --mapping=mapping.csv --dry-run   # liest DIMAG, ändert nichts
php artisan inge:retitle-deliveries --archive=<slug> --mapping=mapping.csv             # umbenennen
```

Ohne `--mapping` nimmt der Befehl die Kennungen, die INGE schon am O hält. Je O zeigt die Tabelle Titel und Signaturanteil vorher und nachher sowie die Aktion:

| Aktion | Bedeutung |
|---|---|
| `rename` | wird umbenannt |
| `unchanged` | trägt schon Titel und Signaturanteil der Vorgabe; INGE hält nur die Kennung fest |
| `skip: no identifier` | keine Kennung im Mapping und keine in INGE |
| `skip: title in DIMAG is not INGE's` | jemand hat den Titel in DIMAG geändert; der Befehl lässt ihn stehen |

Nach jedem Umbenennen liest der Befehl das O wieder aus DIMAG und prüft Titel, Signaturanteil, Entstehungszeitraum, pid und Status 20; ist das O danach nicht abgeschlossen, schliesst er es ab. Bricht er ab, lässt er sich einfach wiederholen: Umbenannte O gelten dann als `unchanged`. Die Liste liegt unter `storage/retitle/<slug>/<run_id>/result.csv`. Mit übersprungenen O endet der Befehl mit Fehlercode 1.

---

## loadxml:test-file

Erstellt eine LoadXML-Testdatei für ein Archiv.

### Verwendung

```bash
php artisan loadxml:test-file --archive=opfikon
```

---
