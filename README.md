# Trading Monitor

Trading Monitor is een lokale webapp voor het analyseren van een Interactive Brokers-portefeuille, Flex-rapporten en read-only marktdata. De applicatie combineert een React/TypeScript-frontend, Node.js-services en een optionele Python/FastAPI-scanner. Het project voert geen orders uit en is geen financieel advies.

## Status

De huidige broncodeversie is **0.43.3**. De repository bevat lokaal gevalideerde broncode en installatiescripts; installatie op een specifieke productieomgeving is niet vanuit deze repository bevestigd. Zie de [versiehistorie](docs/versiehistorie.md) en [validatienotities](docs/validatie.md) voor de vastgelegde controles en beperkingen.

## Repositorystructuur

| Pad | Inhoud |
| --- | --- |
| [`source/`](source/) | Applicatiebron, tests, dependencies, scripts en deploymentconfiguratie |
| [`docs/`](docs/) | Installatie, gebruik, architectuur, validatie en versiehistorie |
| [`release/`](release/) | Release-informatie; er is geen afzonderlijk distributiepakket |
| [`.github/`](.github/) | Pull-request-, issue-, Dependabot- en CI-configuratie |

## Setup en ontwikkeling

Vereisten: Node.js volgens [`source/package.json`](source/package.json) en npm. Voer de hoofdcommando's uit vanuit `source/`:

```bash
cd source
npm ci
npm test
npm run test:frontend
npm run build
```

Voor lokaal ontwikkelen: `npm run dev`. De optionele Python-scanner vereist Python 3.12 of nieuwer; volg de [backendhandleiding](source/backend/README.md). Private IBKR-bestanden horen uitsluitend in de genegeerde map `source/data/private/`; zie de [installatiehandleiding](docs/installatie.md) voor import- en deploymentstappen.

## Belangrijkste mogelijkheden

- Dashboard voor saldo, resultaten, inleg, posities, trades en statistieken.
- Lokale verwerking van IBKR Flex-rapporten en opgeslagen read-only snapshots.
- Read-only synchronisatie via IB Gateway, inclusief status en synchronisatielogboek.
- Aandelen-, IV-, LEAPS-, Martin- en bull-put-spreadanalyses.
- Responsieve donkere en lichte gebruikersinterface.
- Optionele FastAPI/SQLite-breakoutscanner met read-only brokeradapter.

## Documentatie

- [Installatie](docs/installatie.md)
- [Gebruik en berekeningen](docs/gebruik.md)
- [Architectuur](docs/architectuur.md)
- [IBKR-configuratie](docs/IBKR.md)
- [Deployment](docs/DEPLOYMENT.md)
- [Validatie](docs/validatie.md)
- [Privacy en lokale configuratie](docs/privacy.md)
- [Versiehistorie](docs/versiehistorie.md)

Bijdragen en validatieafspraken staan in [CONTRIBUTING.md](CONTRIBUTING.md). Meld beveiligingsproblemen volgens [SECURITY.md](SECURITY.md).
