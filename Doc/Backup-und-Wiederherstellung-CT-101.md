# TIOTStack sichern und CT 101 auf einem Ersatzhost wiederherstellen

**Stand der Bestandsaufnahme: 28.12.2026.** Docker1 läuft als unprivilegierter LXC 101 auf dem Proxmox-Mini-PC. Für die Wiederherstellung des gesamten Stacks ist das Proxmox-Archiv von CT 101 der Ausgangspunkt. Es enthält die Containerkonfiguration, das Root-Dateisystem und das eingeschlossene Datenvolume. GitHub liefert die Stack-Definition und ausgewählte Dienstkonfigurationen. Der Ersatzhost benötigt eine eigene Proxmox-Installation samt Netzwerk-, Storage- und Backup-Konfiguration.

## Speicherorte und Sicherungsstand

| Ort | Inhalt und Funktion |
|---|---|
| Proxmox-Storage `BigDisk` | Produktives `rootfs` mit 25 GiB und `mp0` mit 50 GiB. Auf derselben Storage-ID liegen lokale CT-Archive für ältere Rückkehrpunkte. |
| Arbeitsrechner, `//192.168.178.61/ProxmoxBackup` | Vom Mini-PC getrennter CIFS-Speicher. In Proxmox als `Backup2Flux64` unter `/mnt/pve/Backup2Flux64` eingebunden. Hier liegt das Archiv für einen Ausfall des Mini-PCs. |
| Externe Festplatte am Arbeitsrechner | Der Arbeitsrechner erstellt eine weitere Kopie der Sicherungen. Laufwerkspfad, Kopierintervall und jüngster erfolgreich kopierter Stand sind noch offen. |
| GitHub, `molodeztom/TIOTStack` | `MyIOTstack.yaml`, ausgewählte Dateien für Mosquitto und InfluxDB sowie Betriebsanleitungen. Laufende Datenbanken und Dienstedaten werden aus dem CT-Archiv wiederhergestellt. |

**Belegter Lauf:** Am 28.12.2026 von 11:00:08 bis 11:05:07 Uhr endete der Backup-Task mit Status `OK`. Das Protokoll bestätigt die Aufnahme von `mp0`. Das Archiv auf dem Arbeitsrechner heißt `vzdump-lxc-101-2026_12_28-11_00_08.tar.zst` (2.625.720.301 Byte). Es entstand **vor** dem Grafana-Upgrade und stellt den Stand mit Grafana 10.2.2 wieder her. Für Grafana 13.4.1 einen erfolgreichen Lauf nach dem Upgrade auswählen. Ein vollständiger Wiederherstellungstest ist bisher nicht belegt.

## Was CT 101 sichert

Auf `rootfs` liegen das Linux-System, der Docker-Betrieb und `/home/tom/IOTStack` mit Compose-Datei und Dienstkonfigurationen. Ebenfalls dort liegen das lokale Influx-Sicherungsverzeichnis `/home/tom/IOTStack/backups/influxdb/db` und, seit dem Upgrade, `/home/tom/grafana-backups/`. Jedes CT-Archiv enthält den Stand zum jeweiligen Sicherungszeitpunkt.

Das separate Volume `mp0` ist unter `/home/tom/IOTStack/volumes` eingehängt und mit `backup=1` konfiguriert. Alle Pfade in der Tabelle sind relativ zu diesem Verzeichnis.

| Dienst | Gesicherter Datenpfad | Für den Betrieb relevant |
|---|---|---|
| Grafana | `grafana/data`, `grafana/log` | SQLite-Datenbank mit Dashboards, Datenquellen und Benutzern |
| InfluxDB | `influxdb/data` | Messwerte, Metadaten und Schreibprotokoll der Datenbank |
| Node-RED | `nodered/data` | Flows, Einstellungen und gespeicherte Zugangsdaten |
| Mosquitto | `mosquitto/data`, `mosquitto/log`, `mosquitto/pwfile` | Broker-Daten und Passwortdatei. ACL und Brokerkonfiguration liegen im Stack-Verzeichnis auf dem Root-Dateisystem. |
| Pi-hole | `pihole/etc-pihole`, `pihole/etc-dnsmasq.d` | DNS- und lokale Dienstkonfiguration |
| Portainer | `portainer-ce/data` | Portainer-Einstellungen |
| MQTT Explorer | `mqtt-explorer/config` | Gespeicherte Clientkonfiguration |

## Notfall: Mini-PC ausgefallen

### 1. Ersatzhost und Archiv bereitstellen

1. Proxmox VE auf dem Ersatzgerät installieren. Eine für den gesicherten LXC geeignete Version verwenden. Eine freie Management-IP, die LAN-Bridge und einen aktiven Ziel-Storage für **Container-Volumes** einrichten. Für den ursprünglichen Zuschnitt 25 + 50 GiB und Betriebsreserve einplanen.
2. In Proxmox unter **Datacenter → Storage → Add → SMB/CIFS** die ID `Backup2Flux64`, Server `192.168.178.61`, Share `ProxmoxBackup` und Inhaltstyp **Backup** wählen. Zugangsdaten für die Freigabe über die Oberfläche eingeben. Der Arbeitsrechner muss erreichbar sein.
3. Ist nur die externe Festplatte verfügbar, das gewünschte vollständige `.tar.zst`-Archiv auf eine erreichbare Freigabe oder in ein Verzeichnis auf dem Ersatzhost kopieren. Für die Wiederherstellung genügt ein lesbarer absoluter Archivpfad.

Die folgenden Befehle laufen als **root auf dem Ersatz-Proxmox-Host**. Die Liste zeigt die verfügbaren Sicherungen auf dem Arbeitsrechner:

```bash
pvesm list Backup2Flux64 --content backup --vmid 101
pvesm status --content rootdir
pvesh get /cluster/resources --type vm
```

CT-ID 101 muss im Zielcluster frei sein. Ziel-Storage und Archiv bewusst auswählen. Beispiel mit dem belegten Archiv und einem Ersatz-Storage namens `local-lvm`; den Namen an die tatsächliche Ausgabe anpassen:

```bash
archiv=$(pvesm path 'Backup2Flux64:backup/vzdump-lxc-101-2026_12_28-11_00_08.tar.zst')
ziel=local-lvm
# Bei einer Kopie von der externen Platte stattdessen z. B.:
# archiv=/mnt/rettung/vzdump-lxc-101-2026_12_28-11_00_08.tar.zst
ls -lh "$archiv"
zstd -t "$archiv"
```

Nur bei erfolgreicher Prüfung fortfahren. Der Kompressionstest erkennt Lesefehler im Archiv. Die Prüfung der Dienste erfolgt nach der Wiederherstellung.

### 2. CT wiederherstellen und vor dem ersten Start kontrollieren

```bash
pct restore 101 "$archiv" --storage "$ziel"
pct status 101
pct config 101
```

Mit `--storage` werden die gesicherten Proxmox-Volumes auf dem gewählten Ziel-Storage angelegt. Im Ergebnis prüfen:

- `rootfs` und `mp0` sind vorhanden. `mp0` zeigt auf `/home/tom/IOTStack/volumes` mit `backup=1`.
- `unprivileged: 1` und die Features `nesting=1`, `keyctl=1` sind vorhanden.
- Die in `net0` angegebene Bridge existiert auf dem Ersatzhost und führt ins richtige LAN. Der ursprüngliche Docker1 muss vor der produktiven Übernahme offline sein.

### LAN-Adresse für den Ersatz von Docker1

**Bevorzugt die bisherige IP `192.168.178.53` übernehmen.** Unter **CT 101 → Netzwerk → net0** prüfen, ob die IPv4-Adresse statisch oder per DHCP vergeben wird. Bei statischer Konfiguration Adresse, Präfix und Gateway mit dem LAN abgleichen. Bei DHCP eine vorhandene Zuordnung in der FRITZ!Box für die MAC-Adresse des Ersatz-CT prüfen. Mit derselben freien IP können die bekannten Verweise auf Docker1 bestehen bleiben.

**Falls Docker1 eine neue IP erhält**, die neue statische Adresse oder DHCP-Zuordnung festlegen und die folgenden Stellen prüfen. Die Tabelle beruht auf der Grafana-Datenquelle und dem aktiven Node-RED-Projekt `HomeAutomationNodeRed` vom 28.12.2026.

| Verwendung | Gespeichertes Ziel | Vorgehen bei neuer Docker1-IP |
|---|---|---|
| Grafana und Node-RED → InfluxDB | `influxdb:8086` | Den Docker-Dienstnamen beibehalten. Beide Dienste erreichen InfluxDB über das gemeinsame Docker-Netz. |
| Node-RED → MQTT | `192.168.178.53:1883` | Im Node-RED-Editor den gemeinsamen MQTT-Broker-Konfigurationsknoten öffnen. Als Server `mosquitto` und Port `1883` eintragen, speichern und deployen. Alternativ die neue LAN-IP verwenden. Der eine Eintrag gilt für 57 MQTT-Eingangs- und 30 Ausgangs-Nodes. |
| Home Connect → Node-RED | Rückrufadresse mit `192.168.178.53:1880` | In der Home-Connect-Konfiguration nur den Host der Callback-URL ersetzen. Schema, Port und Pfad beibehalten. Bei hinterlegter Redirect-URI in der Home-Connect-Anwendung dieselbe URL eintragen und die Anmeldung prüfen. |
| Node-RED → Samsung-TV | `192.168.178.32` | Geräteadresse des Fernsehers im Flow „Spülmaschine“. Nur anpassen, wenn der Fernseher selbst eine neue Adresse erhält. |
| PhoneBlock-Webhook | `192.168.178.143` | Adresse in der Funktion „Quelle prüfen / Rufnummer verwerfen“. Beim Wechsel der Docker1-IP beibehalten und den tatsächlichen Absender beim nächsten Webhook prüfen. |

**Außerhalb von Docker1** alle Geräte prüfen, die den Host direkt ansprechen: MQTT-Sensoren mit fest eingetragenem Broker auf die neue LAN-IP und Port 1883 umstellen. Den internen Namen `mosquitto` nur im Docker-Netz verwenden. In der FRITZ!Box und auf Clients gegebenenfalls die verteilte bzw. fest eingetragene Pi-hole-DNS-Adresse ändern. Webhook-Absender, Grafana-Lesezeichen (Port 3000) und Node-RED-Zugriffe (Port 1880) ebenfalls prüfen. Wird ein Hostname wie `docker1.fritz.box` verwendet, seine Auflösung von einem LAN-Client aus kontrollieren. In den geprüften Node-RED-Flows wurde kein expliziter `fritz.box`-Verweis gefunden.

Die CIFS-Adresse `192.168.178.61` gehört zum **Arbeitsrechner mit der Backup-Freigabe** und bleibt bei einem Austausch von Docker1 gültig, solange der Arbeitsrechner seine Adresse behält.

### 3. Produktiv starten und Funktion prüfen

```bash
pct start 101
pct exec 101 -- findmnt -T /home/tom/IOTStack/volumes
pct exec 101 -- docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
pct exec 101 -- curl -fsS http://127.0.0.1:3000/api/health
```

Bei fehlendem Datenmount zuerst die Storage-Zuordnung korrigieren. Den Stack erst nach bestätigtem Mount mit seinen wiederhergestellten Daten betreiben.

| Prüfung | Erwartetes Ergebnis |
|---|---|
| Grafana und InfluxDB | Grafana meldet `database: ok` und die zum Archiv passende Version. In **Room Measurements** oder **Heizung** sind historische Werte sichtbar. Nach Wiederanbindung der Sensoren erscheinen auch neue Messpunkte. |
| Mosquitto und Node-RED | Broker und Node-RED laufen. Einen bekannten Sensor auslösen oder dessen nächstes reguläres Update abwarten und den Weg vom MQTT-Eingang bis zum Dashboard prüfen. |
| Pi-hole | Von einem LAN-Client eine DNS-Abfrage an die gewählte Docker1-Adresse senden, bei Übernahme der bisherigen IP etwa `nslookup example.org 192.168.178.53`. |
| Portainer und MQTT Explorer | Portainer zeigt die erwarteten Container. MQTT Explorer war zeitweise absichtlich gestoppt; seinen Zustand mit dem gewünschten Betrieb vergleichen. |

Anschließend auf dem Ersatzhost die Backup-Jobs für CT 101 und beide gewünschten Ziele prüfen bzw. neu einrichten. Beim nächsten Lauf das Aufgabenprotokoll auf `including mount point mp0` und Abschlussstatus `OK` prüfen. Das neue Archiv auf dem Arbeitsrechner und nach dem Kopierlauf auf der externen Festplatte kontrollieren.

## Regelmäßige Kontrolle

Die letzten erfolgreichen Zeitpunkte für CT-Archiv und externe Kopie festhalten. Nach größeren Änderungen den ersten neuen Sicherungsstand prüfen. Eine separate Restore-Probe und ein zusätzlicher InfluxDB-Backupjob sind vorerst zurückgestellt. Die separate [Grafana-Rollback-Anleitung](Grafana-Rollback-10.2.2.md) betrifft nur die Rücksetzung dieses einzelnen Dienstes.

[Proxmox-Handbuch zu LXC und Wiederherstellung](https://pve.proxmox.com/pve-docs/pct.1.html) · [Backup und Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)
