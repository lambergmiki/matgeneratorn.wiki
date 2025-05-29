## Målbeskrivning

Målet med detta dokument är att skapa överblick över testningen i projektet och sedan dokumentera de enskilda manuella testerna.

## Vad kommer testas och hur?

Jag kommer att använda mig av manuella tester till en början då jag vill få en "känsla" för vilken data och funktionalitet jag är ute efter. Kravspecifikationen må vara hyfsat detaljerad, men som utvecklare vill jag testa på vägen på ett agilt sätt med enhetstester. När jag är nöjd med funktionaliteten kommer jag att introducera komponenttester (även dessa manuella) innan jag släpper applikationen till kunden för betatestande.

Jag kommer alltså använda mig av

* Enhetstester
* Komponenttester
* Betatester

Samtliga manuella, och samtliga kommer i huvudsak att testa webbskrapningen och dess datainsamling.

Övrigt:

* Varje krav kommer att ha ett test
* Det kommer finnas minst ett use case (användarfall) och detta/dessa kommer ha ett eget manuellt testfall
* Jag kommer troligtvis inte introducera automatiska tester i denna kurs, men istället ha en testsvit i Postman som är väldigt lämpligt för mitt testande
* ... Om automatiska tester mot förmodan blir aktuellt så tänker jag på Jest

## Tidsplan

| Uppgift | Testtyp | Syfte & Fokus | Skattad tid | Verklig tid |
|---------|---------|---------------|-------------|-------------|
| **1. Enhetstester – MG-01** | Manuella enhetstester | \- Validera krav MG-01: Generera veckosedel.<br>- Utförs agilt vid kodning för att snabbt upptäcka fel i funktionaliteten. | 4h | 4h |
| **2. Enhetstester – MG-02** | Manuella enhetstester | \- Validera krav MG-02: Filtrera på kategori.<br>- Testas i samband introduktion av filtrering i koden. Säkerställa att filtreringen fungerar enligt kravspecifikationen (use case). | 4h |  |
| **3. Komponenttester** | Automatiska komponenttester | \- Testa integrationen mellan komponenter.<br>- Säkerställa att samverkan mellan komponenter fungerar. | 2h | 2h |
| **4. Betatester** | Manuella betatester | \- Testa applikationens funktionalitet i en produktionsliknande miljö.<br>- Genomföra use-case–baserade tester med verkliga scenarier innan release till kunden. | 30m |  |
| **5. Testrapport** | N/A | Producera en komplett testrapport med dokumenterade tester (utöver de agila enhetstesterna som inte dokumenterats) | 4h |  |

### Kommentarer

- **Enhetstesterna (Uppgift 1 & 2)** är uppdelade för att fokusera på två grundfunktionaliteter, men ändå separata krav: MG-01 och MG-02.
- **Komponenttesterna (Uppgift 3)** säkerställer att integrationen mellan komponenter, t.ex. att filter fungerar med skrapans basfunktionalitet samt att skrapad data renderas korrekt i gränssnittet.
- **Betatesterna (Uppgift 4)** omfattar hela applikationen med användarfall och verkliga scenarier för att bekräfta funktionaliteten inför releasen.
- Betatester ska alltid ske i "produktionsmiljö", dvs inga Postman/manuella tester från serversidan ska förekomma. Stor skillnad mot fas 1-3.

## Use Cases

| Use Case | Beskrivning av Use Case |
|----------|-------------------------|
| UC1 - Hämta slumpvalda recept | Som användare vill man trycka på angiven knapp och få sju st slumpmässigt valda recept presenterade på ett användarvänligt sätt. |
| UC2 - Hämta slumpvalda recept baserat på kategorifilter | Som användare vill jag få receptförslag baserat på vald kategori (protein/veg). |
| UC3 - Hämtning av recept ska slutföras inom rimlig tidsram | Som användare vill jag inte behöva vänta mer än två sekunder (2000ms) på att veckosedeln presenteras. |
| UC4 - Omöjligt att få dublett av ett recept i en slumpad veckosedel | Som användare vill jag aldrig bli presenterad två st likadana recept. |

## Manuell testning & dokumentation

### TC1.1 Generera veckosedel, felmeddelande

* **Use case:** UC1
* **Objective**: Att säkerställa att ett visst felmeddelande visas när recept inte hämtas pga avstängt API.
* **Scenario:** API-fel/fel i webbapplikationens backend – användaren får feedback om att recepten inte kunde hämtas
* **Precondition:** Nätverksuppkoppling, användaren ska befinna sig på startsidan av applikationen. Admin ska ha blivit ombedd att stänga av API:et i koden för testförsöket.
* **Test steps:**
  1. Navigera till webbapplikationen.
  2. Klicka på knappen **“Ge mig recepten!”**.
  3. Observera felmeddelandet.
* **Expected:**
  * Ett simpelt felmeddelande i JSON-format visas för slutanvändaren: _"API seems to be disabled, contact application manager."_

### TC1.2 Generera veckosedel

* **Use case:** UC1
* **Objective:** Att visa att recept hämtas och presenteras på ett förbestämt sätt vid musklick på "Ge mig recepten!"-knappen.
* **Scenario:** API fungerar – användaren får sju receptkort
* **Precondition:** Nätverksuppkoppling, användaren ska befinna sig på startsidan av applikationen.
* **Test steps:**
  1. Navigera till webbapplikationen.
  2. Klicka på knappen **“Ge mig recepten!”**.
  3. Vänta tills recepten renderats.
* **Expected:**
  * Precis sju kort visas.
  * Varje kort innehåller:
    * Maträttens namn (text)
    * URL till receptets ursprungliga hemsida (klickbar länk)
    * Se skärmdump nedan (urklipp från listan med sju recept)
    * ![image.png](uploads/c798d46975cce769a165786e332ab44e/image.png)

### TC1.3 Generera 5 vardagsrecept och 2 helgrecept

* **Use case:** UC1
* **Objective:** Att visa att det vid varje slumpad omgång hämtas 5 vardagsrecept och 2 helgrecept.
* **Scenario:** API fungerar – användaren får sju receptkort
* **Precondition:** Nätverksuppkoppling, Firefox som webbläsare, användaren ska befinna sig på startsidan av applikationen.
* **Test steps:**
  1. Navigera till webbapplikationen.
  2. Klicka på knappen **“Ge mig recepten!”**.
  3. Vänta tills recepten renderats.
  4. Tryck på "Se recept" på ett av recepten för att hamna på Arlas hemsida. Notera om receptet hör till en vardag/helgdag.
  5. Högerklicka vart som helst på sidan och välj "Inspektera".
  6. Ett nytt fönster, "Developer tools", öppnas. I sökfältet söker du på "helg" eller "vardag" beroende på vad du valde i steg 4.
  7. ett \<script\>-stycke kommer att highlightas, säkerställ att "helg" eller "vardag" (se föregående steg) förekommer i det stycket som värde till nyckeln "recipeOccasion". Observera att vissa recept klassas som både "vardag" och "helg". Detta är förväntat beteende från Arla.se.
* **Expected:**
  * Precis sju kort visas.
  * Varje kort innehåller:
    * Maträttens namn (text)
    * URL till receptets ursprungliga hemsida (klickbar länk)
    * Se skärmdump med recept nedan.
    * När man fullföljt steg 7 i "Test steps" ska man se en hel veckosedel med dagsvy (urklipp nedan)
    * ![image.png](uploads/9e7ef349489e3da3d61ef3e13fda434e/image.png)

### TC2.1 Generera en veckosedel enbart med valt filter

* **Use case:** UC2
* **Objective**: Att visa att det alltid presenteras sju st receptkort med vald kategori som huvudingrediens, alternativt för "vego" så visas det endast vegetariska recept.
* **Scenario:** API fungerar, användaren får sju receptkort baserat på vald kategori.
* **Precondition:** Nätverksuppkoppling, användaren ska befinna sig på https://matgeneratorn.se/recipes. En och max en kategori ska vara ibockad.
* **Test steps:**
  1. Välj en av tillgängliga kategorier, "kyckling", "fläsk", "nöt", "fisk" eller "vego".
  2. Klicka på knappen **“Ge mig recepten!”**.
  3. Observera receptkorten som visas.
* **Expected:**
  * Sju st receptkort visas som vars huvudingrediens motsvarar vald kategori, alternativt endast vegetariskt recept om man valt "vego".

### TC4.1 Generera veckosedel på kravställd maxtid

* **Use case:** UC3
* **Objective**: Att generera en veckosedel inom en rimlig tidsram (\<2 sekunder)
* **Scenario:** API fungerar – användaren får sju receptkort i enlighet med TC1.2 och TC1.3
* **Precondition:** Nätverksuppkoppling, användaren ska befinna sig på https://matgeneratorn.se/recipes. Testet ska ske i webbläsaren Firefox.
* **Test steps:**
  1. Klicka på knappen **“Ge mig recepten!”**.
  2. Tryck `CTRL + SHIFT + I`
  3. Developer Tools öppnas i ett nytt fönster, tryck på fliken "Network"
  4. Tryck nu på "Ge mig recepten" i webbapplikationen.
  5. Säkerställ att alla receptkort (7 st) renderats innan du tittar på Developer Tools igen.
  6. Observera sedan antalet ms/sekunder som anropen tog - det kan t.ex. se ut som i skärmdumpen i **Expected** nedan.
* **Expected:**

  Ett resultat i antal millisekunder/sekunder. Här blev det 1.60s.
* ![image.png](uploads/913aca86dcac1c0ce65f4d2da6b08471/image.png)

### 

### TC6.1 Veckosedel genererar aldrig två likadana recept per slump

* **Use case:** UC4
* **Objective**: Att generera en veckosedel utan dubletter
* **Scenario:** API fungerar – användaren får sju receptkort i enlighet med TC1.2 och TC1.3
* **Precondition:** Nätverksuppkoppling, användaren ska befinna sig på https://matgeneratorn.se/recipes.
* **Test steps:**
  1. Välj en av tillgängliga kategorier, "kyckling", "fläsk", "nöt", "fisk" eller "vego".
  2. Klicka på knappen **“Ge mig recepten!”**.
  3. Observera receptkorten som visas och att inget recept upprepas i veckosedeln.

  **Expected:**

  Sju st receptkort där samtliga är unika.

## Automatisk testning & dokumentation

### TC3.1 Komponenttest: Generering av receptkort

* **Use case:** UC1
* **Objective**: Att säkerställa att sju st recept (och dess metadata, titel + URL) hämtats på serversidan, och receptkort renderas på klientsidan.
* **Scenario:** API fungerar, projektet pushas till GitLab och testsviten, inklusive denna, triggas och godkänns i pipelinen.
* **Precondition:** Nätverksuppkoppling, admin kan göra en commit och pusha projektet till GitLab samt följa det via en webbläsare.
* **Test steps:**
  1. Gör en commit, oavsett vad.
  2. Pusha mot GitLab.
  3. Besök https://gitlab.lnu.se/1dv613/student/ml227cr/projects/matgeneratorn
  4. Tryck på symbolen som ersätter den gröna bocken, här, och observera testet.
  5. ![image.png](uploads/6527c8d0b0b83b17a662ee2fb9394745/image.png)
* **Expected:**
* Testet ska bli godkänt (kännetecknas av en grön bock) och hittas i testsviten, här:

  ![image.png](uploads/f5112087516ebcec47b1a44df84c4d00/image.png)