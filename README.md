# breithaupt-energiekonzepte.de

Statische Website fuer `breithaupt-energiekonzepte.de`.

Die produktiven Dateien liegen unter `docs/`. Es gibt keinen Build-Schritt; GitHub Actions synchronisiert den Inhalt von `docs/` per SFTP in den Hetzner-Domainordner.

## Bearbeitung

```bash
vim docs/index.html
vim docs/styles.css
```

Lokale Vorschau:

```bash
cd docs
python3 -m http.server 8081
```

## Deployment

Automatisch bei Push auf `main` ueber `.github/workflows/deploy.yml`.

Erforderliche Secrets:

```text
HETZNER_HOST
HETZNER_PORT
HETZNER_USER
HETZNER_PASSWORD
HETZNER_TARGET_DIR
```

`HETZNER_TARGET_DIR` ist `breithaupt-energiekonzepte.de`.
