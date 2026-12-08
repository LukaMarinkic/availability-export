# availability-export

Sanitisierte Kalender-Verfügbarkeit (Webuntis + Work) als JSON, exportiert vom
`luka-server` via systemd Timer stündlich und hier ins GitHub-Repo gepusht.

Dieses Repo dient als Quelle für GitHub Pages.

Format (`availability.json`):

```json
{
  "generated_at": "2026-12-08T10:00:00+01:00",
  "events": [
    { "start": "2026-12-09T07:45:00+01:00", "end": "2026-12-09T08:30:00+01:00", "title": "Mathematik", "source": "Webuntis", "busy": true }
  ]
}
```

Nur Zeit, Titel, Quelle und `busy`-Flag — keine Räume, Lehrer, Beschreibungen oder
Teilnehmer.

## Deployment (auf luka-server)

Siehe `../DEPLOY.md` im übergeordneten Verzeichnis (nicht Teil dieses Repos).
