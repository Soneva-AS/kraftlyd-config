# Kraftlyd-oppsett

`zones.json` bestemmer hva Kraftlyd-appen viser på Stasjonen: navn på soner og kilder, scenarioene og hvilke parametere på MTX3 hver kontroll styrer. Appen henter filen hver gang den åpnes, så endringer her trenger verken nytt bygg eller ny godkjenning i App Store.

## Slik endrer du

1. Åpne `zones.json` her på GitHub og trykk på blyanten.
2. Gjør endringen og trykk «Commit changes».
3. Lukk og åpne appen. GitHub kan bruke opptil 5 minutter før den nye filen er ute.

## Vanlige endringer

- **Gi nytt navn til en sone eller kilde:** endre `name`, og husk samme navn i `on`-listene til scenarioene som bruker den.
- **Endre et scenario:** `name` og `description` er teksten på kortet, `symbol` er et SF Symbol-navn, og `on` er navnene på det som skal være på. Alt annet blir slått av.
- **Nytt scenario:** kopier et eksisterende og gi det et unikt navn.

## Hvis noe er feil

Appen sjekker filen før den bruker den. Er noe galt, for eksempel et scenario som peker på et navn som ikke finnes, to kontroller med samme navn eller ugyldig JSON, fortsetter appen med forrige fil som virket. Ser du ikke endringen etter 5 minutter, er det sannsynligvis en slik feil.

Ikke endre `version` eller adressene (`MTX:mem_512/...`) uten å snakke med de som lager appen.
