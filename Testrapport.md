## Testrapport, iteration 3... (template med datum etc. var inte färdigställt vid tillfället)

| Test | UC1 | UC2 (placeholder för t.ex. fetch med kategorier) |
|------|:---:|:------------------------------------------------:|
| **TC1.1**<br>Generera veckosedel, felmeddelande | FAIL | \- |
| **TC1.2**<br>Generera veckosedel | FAIL | \- |
| **COVERAGE & SUCCESS** | 2 tests (2 FAIL) | 0 tests |

### Kommentar

* För tillfället fungerar inte receptgeneratorn - algoritmen är OK men det renderas inte på frontenden med EJS, adresseras till iteration 4.

## Testrapport, iteration 4

* Datum: 2025-05-02
* Systemversion: Version 0.1
* Systemtest: Recept-generator-algoritmen tillsammans med frontenden?
* Testmiljö: Firefox, Windows 11

| Test | Use Case | Resultat | Kommentar |
|------|----------|----------|-----------|
| [TC1.1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc11-generera-veckosedel-felmeddelande) Generera veckosedel, felmeddelande | [UC1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | FAIL | Kan inte reproducera felmeddelande eftersom API:et fungerar felfritt. Se ytterligare kommentar nedan. |
| [TC1.2](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc12-generera-veckosedel) Generera veckosedel | [UC1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | PASS | Funktionalitet fungerar, 7 st recept genereras enligt kravspecifikation. |

### Kommentar

Reviderad testtabell, testrapports-mall färdigställd, tester körda på nytt med en fungerande frontend idag. Däremot svårt att simulera felhantering när API:et som används är från tredjepart. Det är på min to-do till nästa vecka - att se till att kunna simulera felmeddelanden för TC1.2, i minsta fall i devmiljö.

P.S. Jag har "bytt plats" på test casen - TC1.1 testar felhantering, TC1.2 testar "korrekt" utfall.

## Testrapport, iteration 5

* Datum: 2025-05-09
* Systemversion: Version 0.2
* Systemtest: Recept-generator-algoritmen tillsammans med frontenden?
* Testmiljö: Firefox, Windows 11

| Test | Use Case | Resultat | Kommentar |
|------|----------|----------|-----------|
| [TC1.1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc11-generera-veckosedel-felmeddelande) Generera veckosedel, felmeddelande | [UC1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | PASS | Boolean-flagga används för att simulera avaktivering av API. |
| [TC1.2](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc12-generera-veckosedel) Generera veckosedel | [UC1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | PASS | Funktionalitet fungerar, 7 st recept genereras enligt kravspecifikation. |
| [TC1.3 ](Generera%205%20vardagsrecept%20och%202%20helgrecept)Generera 5 vardagsrecept och 2 helgrecept | [UC1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | PASS | Funktionalitet som sedan förra veckan fungerar, test nu tillagt för att bekräfta funktion. |

### Kommentar

TC1.1 kan simuleras till PASS nu via en boolean flagga som utvecklaren kan använda för att manuellt stänga av API:et.

## Testrapport, iteration 6

* Datum: 2025-05-16
* Systemversion: Version 0.2
* Systemtest: -
* Testmiljö: -

### Kommentar

Inga ytterligare test skapade eller gjorda denna iteration pga lång sjukdom inom familjen och brist på tid. Fokus legat på utveckling av features och fix av buggar. Hoppas presentera nya tester iteration 7.

## Testrapport, iteration 7

* Datum: 2025-05-23
* Systemversion: Version 0.3
* Systemtest: Recept-generator-algoritmen tillsammans med frontend, kategorifilter, snabb responstid, immunitet mot upprepning
* Testmiljö: Firefox, Windows 11

| Test | Use Case | Resultat | Kommentar |
|------|----------|----------|-----------|
| [TC2.1 Generera en veckosedel enbart med valt filter](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc21-generera-en-veckosedel-enbart-med-valt-filter) | [UC2](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | PASS |  |
| [TC4.1 Generera veckosedel på kravställd maxtid](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc41-generera-veckosedel-p%C3%A5-kravst%C3%A4lld-maxtid) | [UC1 & UC2](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | PASS |  |
| [TC6.1 Veckosedel genererar aldrig två likadana recept per slump](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc61-veckosedel-genererar-aldrig-tv%C3%A5-likadana-recept-per-slump) | [UC1, UC2, UC4](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#use-cases) | PASS |  |

### Kommentar

Antal manuella tester: 6

Antal automatiska tester (ej inkluderade i tabellen): 3, varav 2 inte är knutna till faktiska krav för applikationen.