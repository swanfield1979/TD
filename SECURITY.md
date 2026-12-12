# Beveiligingsbeleid

## Een kwetsbaarheid melden

Meld beveiligingsproblemen niet via een openbaar issue, discussie of pull request.

Gebruik bij voorkeur **Report a vulnerability** op de Security-pagina van deze GitHub-repository wanneer private vulnerability reporting beschikbaar is. Is die optie niet beschikbaar, neem dan privé contact op met de repository-eigenaar via GitHub en deel eerst alleen voldoende informatie om een veilig communicatiekanaal af te spreken.

Vermeld indien mogelijk het betrokken onderdeel en versie/commit, reproduceerbare stappen, mogelijke impact en tijdelijke mitigaties. Plaats geen echte credentials, accountnummers, private Flex-rapporten, snapshots of productieconfiguratie in een melding.

## Ondersteunde code

Beveiligingscorrecties richten zich op de huidige `main`-branch. Oudere versies en lokale deployments kunnen afwijkende configuratie hebben; controleer altijd de actuele broncode en eigen serverinstellingen.

## Operationele grenzen

Trading Monitor is bedoeld voor lokale of afgeschermde inzet. Stel interne API's, IB Gateway of private databestanden niet rechtstreeks beschikbaar op internet. Brokerintegraties horen read-only te blijven en credentials mogen nooit in deze repository worden opgeslagen.
