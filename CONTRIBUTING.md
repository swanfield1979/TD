# Bijdragen aan Trading Monitor

## Voorbereiding

- Gebruik een aparte branch en houd wijzigingen gericht.
- Installeer een Node.js-versie die voldoet aan `source/package.json`.
- Gebruik voor de optionele breakoutbackend Python 3.12 of nieuwer.
- Plaats nooit rekeninggegevens, Flex XML, snapshots, `.env`-bestanden of andere private data in Git.

```bash
cd source
npm ci
python3.12 -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements-lock.txt
```

Kopieer `source/.env.example` alleen naar een lokale, genegeerde `.env` wanneer een workflow dat vereist. Gebruik geen echte credentials in tests.

## Ontwikkelen

Start de frontend vanuit `source/` met `npm run dev`. Lokale API-, LAN- en scannercommando's staan in [`source/README.md`](source/README.md), [`source/backend/README.md`](source/backend/README.md) en [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md).

## Validatie

```bash
cd source
npm test
npm run test:frontend
npm run build
```

Voer bij wijzigingen aan `source/backend/` daarnaast uit:

```bash
cd source/backend
.venv/bin/python -m pytest -q
```

Browserworkflows vereisen een expliciete testbackend en lokale browserinstallatie. Volg de documentatie en gebruik geen productiebackend of live broker als testfixture.

Controleer vóór een pull request vanuit de repositoryroot:

```bash
git diff --check
git status --short
git diff --stat
git diff
```

## Pull requests

Beschrijf wat is gewijzigd en waarom, de daadwerkelijk uitgevoerde controles, niet-uitgevoerde controles en gevolgen voor configuratie, deployment, private data of documentatie. Wijzig applicatiegedrag, dependencies of deploymentconfiguratie niet stilzwijgend.
