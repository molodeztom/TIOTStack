# Grafana auf Docker1 aus der Sicherung auf 10.2.2 zurücksetzen

Diese Anleitung gilt für den Compose-Dienst `grafana` im Projekt `iotstack` auf Docker1 (CT 101). Nach der Rücksetzung zeigt Grafana die Dashboards, Benutzer und Einstellungen vom Sicherungszeitpunkt **28.12.2026, 16:19 Uhr**. Spätere Änderungen bleiben im beiseitegelegten 13.4.1-Datenverzeichnis erhalten. Die InfluxDB-Messwerte liegen separat. [Bericht zum Upgrade und zur Abnahme](2026-12-28-Grafana-Upgrade.md)

## 1. Auf Docker1 anmelden

```bash
ssh tom@192.168.178.53
sudo -i
```

Die folgenden Blöcke in derselben Root-Bash ausführen. Root-Rechte sind für das Archiv und die Datenverzeichnisse erforderlich. Bei einem Fehler bricht die Shell ab. Den letzten ausgegebenen Arbeitspfad für die Wiederaufnahme aufheben.

## 2. Rückkehrpunkt prüfen und Daten vorbereiten

Grafana läuft während dieses Schritts weiter. Das Verzeichnis mit dem Zeitstempel nimmt später auch den bisherigen Produktionsstand auf.

```bash
set -euo pipefail
cd /home/tom/IOTStack
backup=/home/tom/grafana-backups/prod-20261228-161959
old_image=grafana/grafana:local-prod-10.2.2
work=$(mktemp -d "$PWD/volumes/grafana-rollback-$(date +%Y%m%d-%H%M%S)-XXXX")
echo "Arbeitspfad aufheben: $work"
mkdir "$work/restored"
test "$(docker image inspect -f '{{.Id}}' "$old_image")" = "$(cat "$backup/image-id")"
docker inspect -f '{{.Image}}' grafana > "$work/previous-image-id"
test "$(cat "$work/previous-image-id")" = "$(docker image inspect -f '{{.Id}}' grafana/grafana:13.4.1)"
test "$(docker inspect -f '{{range .Mounts}}{{if eq .Destination "/var/lib/grafana"}}{{.Source}}{{end}}{{end}}' grafana)" = "$PWD/volumes/grafana/data"
test "$(docker inspect -f '{{range .Mounts}}{{if eq .Destination "/var/log/grafana"}}{{.Source}}{{end}}{{end}}' grafana)" = "$PWD/volumes/grafana/log"
test -d volumes/grafana/data && test -d volumes/grafana/log
gzip -t "$backup/grafana.tar.gz"
tar -xzpf "$backup/grafana.tar.gz" -C "$work/restored"
test -d "$work/restored/log"
python3 - "$work/restored/data/grafana.db" <<'PY'
import sqlite3, sys
from pathlib import Path
with sqlite3.connect(Path(sys.argv[1]).as_uri() + "?mode=ro", uri=True) as db:
    assert db.execute("PRAGMA integrity_check").fetchall() == [("ok",)]
    dashboards = db.execute("SELECT count(*) FROM dashboard WHERE is_folder=0").fetchone()[0]
    sources = db.execute("SELECT count(*) FROM data_source").fetchone()[0]
    print(f"Datenbank OK: {dashboards} Dashboards, {sources} Datenquelle(n)")
    assert (dashboards, sources) == (14, 1)
PY
```

Für den Neustart muss Compose genau das geprüfte lokale Image verwenden. Die aktuelle Stack-Datei enthält auch die Einstellungen der anderen Dienste. Deshalb wird darin gezielt die eine Grafana-Zeile ersetzt. Die alte Compose-Datei aus dem Archiv dient als Referenz.

```bash
cp -p MyIOTstack.yaml "$work/compose-before.yaml"
python3 - "$work" <<'PY'
from pathlib import Path
import sys
work = Path(sys.argv[1])
content = (work / "compose-before.yaml").read_bytes()
old = b"    image: grafana/grafana:13.4.1"
assert sum(line == old for line in content.splitlines()) == 1
assert content.count(old) == 1
(work / "compose-10.yaml").write_bytes(content.replace(old, b"    image: grafana/grafana:local-prod-10.2.2"))
PY
docker compose -p iotstack --project-directory "$PWD" -f "$work/compose-10.yaml" config -q
```

## 3. Nur Grafana umschalten

Ab `stop grafana` ist Port 3000 kurzzeitig offline. Das Umbenennen erhält den kompletten bisherigen Daten- und Logstand. Die Umleitung in die vorhandene YAML erhält deren Eigentümer und Dateirechte.

```bash
cmp MyIOTstack.yaml "$work/compose-before.yaml"
docker compose -p iotstack -f MyIOTstack.yaml stop grafana
mv -T volumes/grafana "$work/previous"
mv -T "$work/restored" volumes/grafana
cat "$work/compose-10.yaml" > MyIOTstack.yaml
docker compose -p iotstack -f MyIOTstack.yaml up -d --no-deps --pull never grafana
```

## 4. Ergebnis prüfen

```bash
curl --retry 30 --retry-all-errors --retry-delay 2 --max-time 5 -fsS http://127.0.0.1:3000/api/health
test "$(docker inspect -f '{{.Image}}' grafana)" = "$(cat "$backup/image-id")"
```

Erwartet werden `"version": "10.2.2"` und `"database": "ok"`. Im [produktiven Grafana](http://192.168.178.53:3000/) anmelden und **Room Measurements** sowie **Heizung** öffnen. Einen historischen Zeitraum und anschließend die letzten 15 Minuten prüfen. Den Arbeitspfad und die Originalsicherung aufbewahren. Die lokale Compose-Datei verweist jetzt auch bei einem späteren Neustart auf 10.2.2.

## Falls der Start fehlschlägt oder 13.4.1 wieder benötigt wird

Für die Diagnose zunächst `docker logs --tail 100 grafana` ansehen. Hat die Shell nach einem Fehler beendet, erneut mit `sudo -i` anmelden, nach `/home/tom/IOTStack` wechseln und `work` auf den **exakten in Schritt 2 ausgegebenen Pfad** setzen. Die folgenden Befehle setzen voraus, dass der bisherige Stand bereits nach `$work/previous` verschoben wurde. Ist das Verzeichnis nicht vorhanden, zuerst die Pfade aus Schritt 3 prüfen.

```bash
set -euo pipefail
cd /home/tom/IOTStack
test -s "$work/previous/data/grafana.db"
test -s "$work/compose-before.yaml"
test "$(cat "$work/previous-image-id")" = "$(docker image inspect -f '{{.Id}}' grafana/grafana:13.4.1)"
test ! -e "$work/attempt-10"
docker compose -p iotstack -f MyIOTstack.yaml stop grafana
if [ -d volumes/grafana ]; then mv -T volumes/grafana "$work/attempt-10"; fi
mv -T "$work/previous" volumes/grafana
cat "$work/compose-before.yaml" > MyIOTstack.yaml
docker compose -p iotstack -f MyIOTstack.yaml up -d --no-deps --pull never grafana
curl --retry 30 --retry-all-errors --retry-delay 2 --max-time 5 -fsS http://127.0.0.1:3000/api/health
```

Hier werden `13.4.1` und `database: ok` erwartet.
