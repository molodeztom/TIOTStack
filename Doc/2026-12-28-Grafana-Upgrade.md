# Grafana-Upgrade und Pi-hole-Image im IOTStack

Am 28. Dezember 2026 wurde Grafana auf Docker1 (Proxmox-CT 101) von 10.2.2 auf 13.4.1 aktualisiert. Der produktive Dienst läuft auf Port 3000. Die Compose-Datei `MyIOTstack.yaml` legte das Image beim Upgrade mit `grafana/grafana:13.4.1` fest. [Grafana-Commit a2575eb](https://github.com/molodeztom/TIOTStack/commit/a2575ebba1e9225e6d95077204dddaf324e753b9)

## Test und Abnahme

Für den Vergleich lief auf Port 3001 eine Kopie mit eigener Grafana-Datenbank, eigenem Anmelde-Cookie und deaktivierter Alarmauswertung. Zuerst wurde die Kopie auf 10.2.2 mit der Produktion verglichen. Anschließend wurde ihr eigener Datenstand auf 13.4.1 migriert und abgenommen.

Bei den Gauges in **Room Measurements** und **Heizung** kann die neue Darstellung zusätzlich den Seriennamen anzeigen. Für Panels mit einem Sensor blendet **Text mode → Value** diesen Namen aus. Der Messwert erscheint heller und sitzt höher im Bogen. Die neue Darstellung wurde akzeptiert.

## Produktion und Prüfung

Vor der Migration wurde nur der Grafana-Dienst gestoppt. Seine produktiven Daten und Logs wurden gesichert. Das entpackte Archiv bestand die SQLite-Integritätsprüfung. Anschließend startete Docker Compose den Dienst mit dem im Test geprüften Image und dem produktiven Datenverzeichnis.

Nach dem Upgrade meldete `/api/health` Version 13.4.1 und Datenbankstatus `ok`. In der geprüften Datenbank waren vor und nach der Migration 14 Dashboards und eine InfluxDB-Datenquelle vorhanden. InfluxDB 1.8.10 antwortete aus dem produktiven Grafana-Container. Nach dem visuellen Vergleich auf Port 3000 wurden beide Testcontainer und ihre Testdaten entfernt. Port 3001 wurde freigegeben.

### Textanzeige der Gauges unter 13.4.1

Alle 36 Gauge-Panels in den sechs betroffenen Dashboards verwendeten **Text mode → Value** und zeigten den Messwert ohne Seriennamen. 32 Panels wurden umgestellt. Vier Panels in **Room Measurements** verwendeten diese Einstellung bereits. Nach dem Speichern wurden alle sechs Dashboards erneut geöffnet und die Einstellung aller 36 Gauges geprüft.

Die Sicherung der Dashboarddefinitionen vor der Umstellung liegt auf Docker1 unter `/home/tom/grafana-backups/gauge-dashboards-GaWeVs/dashboards.json`.

## Sicherung und Rückkehrpunkt auf Docker1

| Bestandteil | Speicherort |
|---|---|
| Sicherungsverzeichnis | `/home/tom/grafana-backups/prod-20261228-161959/` |
| Daten und Logs vor der Migration | `grafana.tar.gz` im Sicherungsverzeichnis |
| Ursprüngliche Compose-Datei und Image-ID | `MyIOTstack.yaml` und `image-id` im Sicherungsverzeichnis |
| Lokal aufbewahrtes Image | `grafana/grafana:local-prod-10.2.2` |

Für eine Rückkehr auf 10.2.2 gehören das gesicherte Datenverzeichnis und das aufgezeichnete alte Image zusammen. Die ursprüngliche Compose-Datei enthält einen unversionierten Grafana-Image-Verweis. Für eine Wiederherstellung ist daher das lokale Rückkehr-Image anhand der gesicherten Image-ID zu wählen. Eine Wiederherstellung wurde nicht durchgeführt.

## Produktivwechsel auf 12.4.18

Bei den Raum- und Heizungswerten war die klassische Gauge leichter abzulesen: Die Zahl übernahm die Farbe des Bogens und stand weiter unten. In 13.4.1 blendete **Text mode → Value** den Seriennamen aus, die Zahl blieb jedoch hell und saß höher. Deshalb läuft auf Port 3000 jetzt **Grafana 12.4.18**. Die Compose-Datei setzt `grafana/grafana:12.4.18` und deaktiviert das neue Design mit `GF_FEATURE_TOGGLES_DISABLE=newGauge`. Die klassische Darstellung wurde auf der produktiven Instanz visuell bestätigt.

Ausgangspunkt war eine eigene Kopie der Grafana-Sicherung von 10.2.2. Damit entfiel die unter 13.4.1 vorgenommene Sammeländerung auf **Value**. Nach der Umstellung waren 14 Dashboards und die InfluxDB-Datenquelle vorhanden. InfluxDB 1.8.10 und Node-RED liefen durchgehend weiter.

**Sicherung von 13.4.1 auf Docker1:** `/home/tom/grafana-backups/pre-12.4.18-20261228-180805/grafana-13.4.1.tar.gz` enthält die Grafana-Daten und Logs unmittelbar vor der Umschaltung. Im selben Verzeichnis liegen die damalige Compose-Datei (`compose-before.yaml`), die Image-ID (`image-id`) und der Dashboardexport (`dashboards-13.json`).

## Pi-hole

Ein separater Commit übernahm den auf Docker1 bereits eingetragenen Image-Tag `pihole/pihole:latest` anstelle von `pihole/pihole:2026.04.0`. Bei diesem Git-Abgleich wurde Pi-hole weder aktualisiert noch neu gestartet. Die Compose-Datei verwendet im Repository weiterhin CRLF-Zeilenenden. [Pi-hole-Commit 719ff8f](https://github.com/molodeztom/TIOTStack/commit/719ff8fb8c93244559f5b2ddf0ff08a6384ee13f)
