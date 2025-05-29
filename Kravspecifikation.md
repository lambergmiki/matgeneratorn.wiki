## 1. Funktionella krav

* Generera veckosedel: Användaren kan generera upp till en hel veckas meny med olika maträtter.
* Filtrering efter kategori: Ge möjlighet att välja mellan exempelvis köttbaserade eller vegetariska alternativ.
* Spara och delslumpa: Möjlighet att spara ett antal recept och slumpa övriga, igen.
* Smart algoritm: Genererar aldrig en veckosedel med soppa fem dagar i rad, fisk tre dagar i veckan, eller fläsk hela veckan. Parametrar som bör tas i beaktning och utvärderas nogrannt.

Användarfall:
* Som användare vill jag snabbt få en veckomeny för att undvika att fatta stressade beslut inför veckan.
* Som användare vill jag kunna filtrera på mina kostpreferenser, så att jag alltid får relevanta förslag.
* Som användare vill jag inte få liknande förslag i följd - t.ex. fisk tre gånger/vecka, eller soppa tre dagar i rad.

## 2. Ickefunktionella produktkrav (non-functional product requirements)

Användarvänlighet: Gränssnittet ska vara intuitivt och enkelt att förstå för alla, oavsett ålder.

Prestanda: Applikationen ska aldrig upplevas trög eller långsam (i.e. slumpa en veckosedel ska aldrig ta >1500ms, ungefär).

Skalbarhet: Arkitekturen ska tillåta framtida planerade features som bl.a.
* Möjlighet att skapa en profil....
* ... och spara recept till nästa besök
* 

## 3. Organisationskrav (non-functional organizational requirements)

Jag kommer att köra HTML/CSS/JavaScript för frontend, och JavaScript även för backend. Node.js tillsammans med Express. Applikationen ska hostas via Nginx. För framtida features som kräver databas kommer jag att använda PostgreSQL.

### 3.1 Versionshantering

Git ska användas för versionshantering och tanken är att nyttja två branches för att hantera utvecklingen på ett strukturerat sätt - en `main` och en `feature` branch. Den sistnämnda är då den experimentella branchen för nya features.
### 3.2 Kodstandard

Kodstandard för JavaScript kommer att följas i enlighet med ESLint och JSDoc.

### 3.3 Koddokumentation

Kommentarer för komplex kod och dokumentation för funktioner, klasser m.m. i enlighet med vad som förväntas av JSDoc kommer att finnas i kodfilen. En README med övrig information (Projektbeskrivning, how-to-use, teknisk arkitektur etc.) kommer också att finnas till hands.

## 4. Externa krav (non-functional external requirements)

### 4.1 Etiska krav

Min applikation har inga särskilda förhållningsregler ur ett etiskt perspektiv - avsikten är att tillgodose alla med behovet av ett eller flera recept, upp till en hel veckosedel (per slumpgenerering) recept efter deras preferens. Vid start kommer jag **inte** att kunna garantera recept som är *veganska*, utan istället *vegetariska*. Anledningen är en teknisk sådan - att jag inte har resurserna för att filtrera och sortera på den detaljnivån. Det är något jag önskar göra i framtiden, men som inte är i scopet för projektets gång.

Med det sagt är det slutanvändarens slutgiltiga ansvar att titta och kontrollera råvarorna som används i recepten och om dessa är lämpliga eller inte för användaren själv. Jag är inte ansvarig för innehållet i recepten.

Som jag nämner i 4.2 Lagar & Standarder så finns det ingen risk för känsliga uppgifter att läcka fram till dess att jag börjar lagra personuppgifter. I övrigt kommre applikationen bara tillhandahålla information som redan är publicerad och därmed synlig på webben.

### 4.2 Lagar & Standarder

Då min tjänst bygger på konceptet att skrapa webbsidor på innehåll som jag sedan kommer att använda i min applikation, för mina användare, kommer jag på förhand informera berörda webbsidor och deras IT-ansvariga om att trafiken från mitt håll beror på just detta projekt, att jag inte har onda avsikter eller tjänar några pengar på deras innehåll.

I nuläget hanteras inga personuppgifter, då användaren anonymt kan använda tjänsten för att slumpa fram recept och generera veckomenyer.

Framtida funktionalitet (ej nödvändigtvis under projektets gång):
Det finns planer på att implementera en inloggningsfunktion där användaren ska kunna spara egna recept (i form av URL:er) och slumpa veckomenyer utifrån dessa.

Om detta införs kommer följande personuppgifter att behandlas:
- Förnamn
- Efternamn
- E-postadress

Dessa uppgifter kommer att kopplas till användarens sparade recept i databasen. Uppgifterna samlas in endast i syfte att tillhandahålla den beskrivna tjänsten – de kommer inte att säljas, delas eller användas i andra syften.

Användaren kommer att informeras om detta vid registrering och behöva godkänna hanteringen. Det kommer även att finnas en funktion för att
begära ut sina sparade uppgifter, och radera sitt konto med tillhörande data om så önskas.

All hantering sker i enlighet med GDPR.