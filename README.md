# Speaker
![Bygg og deploy app](https://github.com/navikt/helse-speaker/actions/workflows/main.yml/badge.svg)

Publiserer definisjonene av varsler til saksbehandleren når de endres i Sanity. Tekstene redigeres i [Spalten](https://github.com/navikt/helse-spalten), og Spesialist bruker dem når varslene vises i Speil.

## Hva appen gjør

Appen lytter hele tiden på endringer i varseldefinisjonene i Sanity. Når en definisjon er endret, legger appen den nye versjonen på rapiden. I prod publiseres ikke definisjoner som er merket at de ikke skal i produksjon.

Appen husker hvilken endring den sist behandlet, slik at den fortsetter der den slapp etter en omstart.

## Integrasjoner

- **Mottar** endringer i varseldefinisjoner fra Sanity.
- **Sender** varseldefinisjonene på rapiden. Spesialist leser dem.
- **Lagrer** hvor langt den har kommet i en GCP-bøtte.

## Drift

Lytteren kobler til på nytt når tilkoblingen til Sanity avsluttes, med eller uten feil. Feil logges før nytt forsøk. `/isalive` svarer med 503 hvis lytteren avsluttes uventet.

## Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

### For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen [#sykepenger-værsågod](https://nav-it.slack.com/archives/C019637N90X).
