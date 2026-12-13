# WTV Driver Market V3.6

Update auf Basis von V3.5.2. Alle 21 bisherigen Commands, gespeicherten Fahrer, Transfers, Verträge, Marktwerte, Klauseln, Saisonstände und Railway-Volume bleiben erhalten. Keine Fahrerlimits.

## Neu: Fahrerstatus automatisch erkennen

Discord-Teamrollen und bestehender Transferablauf bleiben unverändert. Liga-/EF-Rollen werden nur **gelesen**, nicht vom Bot vergeben oder entfernt.

| Rollen | Status |
|---|---|
| Liga 1 | Liga 1 · Stammfahrer |
| Liga 2 | Liga 2 · Stammfahrer |
| Liga 1 + Ersatzfahrer | Liga 1 · Ersatzfahrer |
| Liga 2 + Ersatzfahrer | Liga 2 · Ersatzfahrer |
| Liga 1 + Liga 2 + Ersatzfahrer | Liga 1 & 2 · Ersatzfahrer |
| Nur Ersatzfahrer | Ersatzfahrer · Liga offen |
| Liga 1 + Liga 2, ohne EF | Liga 1 & 2 · Rollen prüfen |
| Keine der drei Rollen | Nicht zugeordnet |

Die EF-Rolle hat Vorrang. Bei fehlender/eindeutig nicht auflösbarer Rollenkonfiguration zeigt der Bot „Status nicht verifiziert“, statt Fahrer fälschlich als Stammfahrer einzutragen. Bei nicht im Cache vorhandenen Mitgliedern wird ebenfalls kein Live-Status behauptet.

### Railway-Rollen (empfohlen)

Discord: Einstellungen → Erweitert → Entwicklermodus aktivieren. Servereinstellungen → Rollen → Rechtsklick auf Rolle → Rollen-ID kopieren. Für den jeweiligen Server in Railway unter Variables hinterlegen:

| VARIABLE_NAME | VALUE |
|---|---|
| `LIGA1_ROLE_ID` | ID der Liga-1-Rolle |
| `LIGA2_ROLE_ID` | ID der Liga-2-Rolle |
| `ERSATZFAHRER_ROLE_ID` | ID der EF-Rolle |

Keine Dollarzeichen, keine Klammern. IDs müssen unterschiedlich sein. Ohne Variable versucht der Bot pro Rolle die exakten Namen `Liga 1` oder `L1`, `Liga 2` oder `L2`, `Ersatzfahrer` oder `EF` (Groß-/Kleinschreibung egal). Bei mehreren passenden Namen sind IDs erforderlich. `/botstatus` zeigt den Erkennungsstatus. Server Members Intent muss aktiv bleiben.

- `/adddriver`, `/transferdriver`: Status wird automatisch aus Rollen übernommen; keine zusätzlichen Eingabefelder.
- `/drivermarket`: Team-Kader nach Fahrerstatus gruppiert, beliebig viele Fahrer mit Seitenwechsel (4 pro Seite). Kein Limit für Stamm- oder Ersatzfahrer.
- `/alldrivers`, `/driverinfo`: Anzeige des Fahrerstatus.
- `/driverhistory`: protokolliert spätere Rollenstatus-Änderungen. Erster erkannter Status bei älteren Fahrerdaten ist ein Ausgangswert; frühere Rollenverläufe werden nicht erfunden.
- Bei Rollenänderungen und Bot-Start wird der Status aktualisiert; erneutes Öffnen von `/drivermarket` bzw. `/alldrivers` zeigt den aktuellen Stand. Bereits geöffnete Ansichten sind Momentaufnahmen. Vertrag, Marktwert und Team werden dadurch nicht geändert.

## Neu: /newseason

Nur `/newseason` eingeben, Enter drücken und die private Sicherheitsabfrage beantworten. Grün = bestätigen, Rot = abbrechen. 60 Sekunden gültig, nur der ausführende Administrator darf bestätigen. Doppelklick und veraltete Abfragen werden abgefangen. Verträge ändern sich erst nach Ja; `/undoseason` bleibt unverändert verfügbar.

Nach dem Update keine alte Slash-Command-Vorlage verwenden; Discord mit Strg+R neuladen. Bei doppelten Commands die vorhandene Option `CLEAR_GLOBAL_COMMANDS=1` einmalig nutzen (nur bei Nutzung der App ausschließlich auf dem WTV-Server), dann wieder 0.

## Railway
- Bestehendes GitHub-Repository: bot.py ersetzen; requirements.txt (discord.py==2.6.3, python-dotenv) und .python-version (3.12) beibehalten.
- Start Command: python bot.py
- DISCORD_TOKEN: Token der richtigen Discord-App.
- GUILD_ID: ID des Servers, auf dem Commands registriert werden sollen.
- Bestehendes Volume /data erhalten (RAILWAY_VOLUME_MOUNT_PATH setzt Railway).
- OPTIONAL: TEAM_ROLES_JSON für einen Testserver mit anderen Rollen-IDs, JSON-Objekt Teamname -> Rollen-ID. Ohne Variable bleiben Red Bull Racing und Ferrari aus V2.3 erhalten. Discord-Rollen-IDs unterscheiden sich zwischen Servern.
- OPTIONAL: TRANSFER_ADMIN_ROLE_ID für die Transferleitung auf dem jeweiligen Server. Ohne Variable nur Administratoren. Saison-, Audit- und Datenstatus-Commands bleiben Administratoren vorbehalten.
- OPTIONAL: CLEAR_GLOBAL_COMMANDS=1 löscht nach erfolgreichem Guild-Sync die alten globalen Commands derselben Discord-App auf allen Servern. Nur verwenden, wenn diese App bewusst ausschließlich für einen registrierten Server genutzt wird; danach Variable entfernen.
- Nur eine laufende Instanz pro Token. Test- und Hauptbot benötigen getrennte Anwendungen/Tokens und getrennte Volumes. Token nie in GitHub speichern.

## Discord
Installation: bot und applications.commands. Server Members Intent AN. Message Content Intent und Presence Intent nicht erforderlich.
Bot-Rechte: View Channels, Send Messages, Embed Links, Read Message History, Manage Roles.
Bot-Rolle oberhalb der Ferrari-/Red-Bull-Rollen. Administrator für den Bot nicht nötig.

## Commands
Öffentlich: /drivermarket, /alldrivers, /driverinfo, /help, /version, /seasonstatus, /topmarketvalue, /driverhistory, /transfers.
Transferleitung/Administrator: /adddriver, /editdriver, /transferdriver, /removedriver, /renewcontract, /setmarketvalue, /botstatus.
Administrator: /saison, /datastatus, /auditlog, /newseason, /undoseason.

## Testablauf
1. Auf Testserver mit separatem Testtoken und Testvolume /version (V3.6, 21 Commands), /botstatus (Rollen) und /datastatus prüfen.
2. Einen Fahrer mit Ferrari-Rolle hinzufügen, /driverinfo und /topmarketvalue (ein Fahrer) prüfen.
3. /transferdriver zu Red Bull Racing, danach /transfers und /driverhistory; /editdriver und /setmarketvalue testen.
4. /renewcontract mit 2 Saisons; /newseason → Ja-Button -> 1 Saison; /undoseason bestaetigen:Ja -> 2 Saisons.
5. Redeploy und Datenstatus kontrollieren. Auf dem Hauptbot vorher Volume-Backup erstellen; gleiche Datei bot.py übernehmen; Testinstanz getrennt lassen.
6. Erst nach Testfreigabe Hauptbot produktiv einsetzen.

## Daten
V2.3-Transfers sind sofort sichtbar. Historische Audit-Einträge ohne Fahrer-ID bleiben im /auditlog, weil gleiche/wechselnde Namen keine sichere Zuordnung erlauben. Neuere Marktwert-/Vertragsänderungen werden mit Fahrer-ID gespeichert. /renewcontract setzt die neue Gesamtlaufzeit, addiert nicht automatisch.
Saison-Undo stellt nur die beim letzten V3.5-Saisonwechsel geänderten Vertragslaufzeiten wieder her; blockiert bei geänderten/entfernten betroffenen Fahrern. /saison ändert nur die Saisonzahl und verwirft bei Änderung einen veralteten Undo-Stand.
Alte Volumes vor Änderungen sichern. Bei beschädigter Hauptdatei wird das Backup gelesen; bei beiden unlesbaren Dateien wird nicht mit leeren Daten überschrieben.

## Verifikation
python -m py_compile bot.py
python -m unittest -v test_market test_v36
26 lokale Tests bestanden (19 bestehende Regressionstests, 7 V3.6-Tests), mit discord.py 2.6.3 und simulierten Discord-Interaktionen. Kein Live-Discord-/Railway-Test in diesem Paket.
