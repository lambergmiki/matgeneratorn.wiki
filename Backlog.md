# Product Backlog

## Kravlista

| ID | Namn | Typ | Status | Prioritet | Beroenden | Testfall | Beskrivning |
|----|------|-----|--------|-----------|-----------|----------|-------------|
| MG-001 Sätt upp applikation | Sätt upp applikation | Funktionellt | Avslutad | Hög | \- | \- | Applikationen ska kunna nås via `npm run dev` och visa någon form av gränssnitt/funktionalitet |
| MG-01 | Generera veckosedel | Funktionellt | Avslutad | Hög | MG-001 | [TC1.2](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc12-generera-veckosedel), [TC1.3](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc13-generera-5-vardagsrecept-och-2-helgrecept) | Användaren ska kunna generera en veckosedel som består av sju st receptlänkar |
| MG-02 | Filtrera på kategori | Funktionellt | Avslutad | Hög | MG-01 | [TC2.1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc21-generera-en-veckosedel-enbart-med-valt-filter) | Användaren ska kunna generera en veckosedel baserat på ifyllt filter |
| MG-03 | Spara och delslumpa | Funktionellt | Under utveckling | Medel | MG-01, MG-02 |  | Användaren ska kunna tillfälligt spara framslumpade recept och slumpa icke-sparade recept på nytt |
| MG-04 | Snabb responstid | Kvalitetskrav | Under utveckling | Medel | MG-01 | [TC4.1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc41-generera-veckosedel-p%C3%A5-kravst%C3%A4lld-maxtid) | Användaren vill inte behöva vänta orimligt länge för en genererad veckosedel |
| MG-05 | Användarvänligt gränssnitt | Kvalitetskrav | Under utveckling | Låg | \- |  | Applikationen ska vara enkel att förstå och okomplicerad |
| MG-06 | Immunitet mot upprepning | Funktionellt/Kvalitetskrav | Avslutad | Medel | MG-01 | [TC6.1](https://gitlab.lnu.se/1dv613/student/ml227cr/project/-/wikis/Testning/Testspecifikation#tc61-veckosedel-genererar-aldrig-tv%C3%A5-likadana-recept-per-slump) | Användaren ska aldrig presenteras samma recept två eller fler gånger under en veckosedels-slump. |

---

## Detaljerade kravspecifikationer

### MG-01:

- **Typ:** Funktionellt krav
- **Status:** Avslutad :white_check_mark:
- **Prioritet:** Hög
- **Beroenden:** MG-001
- **Testfall:**
  - Användaren klickar på "Generera veckosedel" och systemet visar exakt sju receptlänkar.
- **Beskrivning:** Användaren ska kunna generera en veckosedel som består av ett (1) till sju (7) receptlänkar.

#### Delkrav:

1. Det ska alltid presenteras 5 st vardagsrecept och 2 st helgrecept enligt kategorisering som framkommer i test. :white_check_mark:

### MG-02: Filtrera på en eller flera kategorier

- **Typ:** Funktionellt krav
- **Status:** Avslutad :white_check_mark:
- **Prioritet:** Hög
- **Beroenden:** MG-01
- **Testfall:**
  - Användaren väljer en kategori, t.ex. "vegetariskt" och klickar på "Generera recept"-knappen, systemet ska då endast visa recept som matchar den valda kategorin.
  - Användaren väljer flera kategorier (t.ex. "vegetariskt" & "fisk") och klickar på "Generera recept"-knappen, systemet ska då endast visa recept som matchar valda kategorier. **\<- Ej implementerad inom tidsramen och klassad som out of scope för kursen.**
- **Beskrivning:**\
  Dessa filter tillämpas vid slumpgenereringen så att endast relevanta recept inkluderas. Systemet ska även hantera kombinerade filter. som beskrivet i testfall #2. Inte kravställt på fördelningen mellan antalet recept av respektive kategori vid flera kategorier valda.

#### Delkrav

1. **Kunna filtrera på en kategori:** Användaren ska kunna filtrera på en enskild kategori. :white_check_mark:

### MG-03: Spara och delslumpa

- **Typ:** Funktionellt krav
- **Status:** Under utveckling
- **Prioritet:** Låg
- **Beroenden:** MG-01, MG-02
- **Testfall:**
  - Kontrollera att en genererad veckosedel kan sparas och återkallas vid ett senare tillfälle.
  - Vid en ny generering ska tidigare sparade recept behållas medan övriga ersätts med nya.
  - Systemet ska erbjuda möjlighet att radera sparade val.
- **Beskrivning:**\
  Systemet ska erbjuda funktionalitet att spara ett eller flera framslumpade recept, för att sedan kunna slumpa om icke-sparade recept. Detta ger användaren möjlighet att bevara intressanta recept och fortsätta leta för att fylla kvoten (antalet recept man söker efter).

#### Delkrav

1. **Spara-funktion:** Användaren ska med ett klick kunna spara ett visst recept för att kunna slumpa om övriga.

### MG-04: Snabb responstid

- **Typ:** Kvalitetskrav
- **Status:** Avslutad :white_check_mark:
- **Prioritet:** Medel
- **Beroenden:** MG-01
- **Testfall:**
  - Mät responstiden för generering av en veckosedel och verifiera att den understiger ett definierat tröskelvärde (t.ex. 2 sekunder).
  - Mät responstid även när kategorier bockas i (som eventuellt förlänger söktiden på recept som uppfyller kriterierna).
- **Beskrivning:**\
  Systemet ska designas med en optimerad backend, med asynkrona processer och eventuell cachning om det är nödvändigt. Detta för att minimera väntetid och garantera en smidig användarupplevelse.

#### Delkrav

1. **Caching:** Implementera caching där det är möjligt för att minska serverbelastning vid upprepade anrop. :white_check_mark:
2. **Optimerade frågeställningar (algoritmer):** Säkerställ att alla databasfrågor och API-anrop är optimerade för snabbhet. **\<- Delvis implementerat. API-anrop är effektiva och responstiden är snabb (\<1000ms), men ingen databas nyttjas.**

### MG-05: Användarvänligt gränssnitt

- **Typ:** Kvalitetskrav
- **Status:** Under utveckling
- **Prioritet:** Låg
- **Beroenden:** –
- **Testfall:**
  - Genomför användartester med både tekniskt kunniga och mindre erfarna användare - samla in feedback om gränssnittets design och navigering.
- **Beskrivning:**\
  Applikationen ska utformas med ett lättförståeligt och responsivt gränssnitt. Applikationen ska erbjuda en logisk navigationsstruktur samt en konsekvent visuell stil.

#### Delkrav

1. **Responsiv design:** Gränssnittet ska automatiskt anpassa sig till olika enheter och skärmstorlekar med media queries.
2. **Tillgänglighet:** Designen ska ta hänsyn till kontraster, textstorlek och enkel navigering. :white_check_mark:

### MG-06: Immunitet mot upprepning

- **Typ:** Funktionellt/Kvalitetskrav
- **Status:** Avslutad :white_check_mark:
- **Prioritet:** Medel
- **Beroenden:** MG-01
- **Testfall:**
  - Generera flera veckosedlar i rad och verifiera att samma recept inte används upprepade gånger inom en given period (t.ex. inom samma vecka).
  - Kontrollera att systemet undviker olämpliga mönster, som att exempelvis visa "helgrätter" på vardagar, soppa fem dagar i rad osv.
  - Validera att sparade veckosedlar undantas från framtida slumpval.
- **Beskrivning:**\
  För att säkerställa variation i veckosedlarna ska systemet ha mekanismer för att undvika upprepning inom spannet av t.ex. 14 dagar. Detta uppnås genom att lagra tidigare genererade veckosedlar samt genom att implementera regler som styr hur ofta ett recept kan förekomma.

#### Delkrav

OBS! Båda delkraven är pausade av följande anledning:

_Ej implementerade inom tidsramen för kursen. Det finns \>3500 recept i slumppoolen och jag anser därför att utveckling för detta delkrav är lågprioriterat pga låg påverkan på användarupplevelsen._

1. **Historikspårning:** Systemet ska logga tidigare genererade veckosedlar för att kunna jämföra och undvika duplicering.
2. **Tidsbaserad variation:** Inför regler som säkerställer att ett recept inte används mer än ett visst antal gånger inom en bestämd period (exempelvis under en vecka eller månad).

---

---

## Testfall

WIP