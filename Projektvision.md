
# Title
 
|              |                                          |
|--------------|------------------------------------------|
| Namn         | Miki Lamberg                                 |
| Användarnamn | ml227cr                                  |
| Studieform   | Distans                                  |
| Projektnamn  | Matgeneratorn                            |
| Tekniker     | JS, HTML/CSS, Nginx, Node.js, Express, PostgreSQL |

## Bakgrund och problembeskrivning

> Beskriv **det problem systemet skall lösa**, alternativt det behov eller den möjlighet som finns med det nya systemet.

Kreativiteten är inte alltid på topp när vi vecka in, vecka ut ska planera eller bestämma vad vi ska äta. Det leder ofta till...
- stress inför beslut
- dyra och/eller onödiga inköp
- bristande variation i kosten

Det påverkar inte bara plånboken, utan även hälsan i många fall.
Så, oavsett vilket problem du upplever i samband med att bestämma vad som ska ätas, så underlättar den här applikationen för dig i din vardag, vare sig du...
- letar efter recept för X, Y eller Z
- vill ha framförhållning/planera maträtter bättre, eller...
- ... helt enkelt saknar inspiration

## Användar/mål-grupper

> Beskriv de **tilltänkta användarna**, ju mindre generell din beskrivning är desto enklare att bygga en bra applikation.

Målgruppen är alla som lagar mat i sitt hushåll, som, med bakgrund i problembeskrivningen, behöver stöd i vardagen med vad som ska lagas och ätas.

Målgruppen blir med andra ord väldigt stor och bred: män och kvinnor, ungdomar och vuxna. Därför är ambitionen att applikationen ska vara enkel och intuitiv - att använda den ska vara naturligt även för den som inte är datorvan, och applikationen ska kunna köras på i stort sett alla maskiner via en webbläsare.

De som inte äter hemma regelbundet samt de som inte surfar eller använder en dator/smartphone till vardags faller naturligtvis bort från ovan nämnda målgrupp.

## Marknad

> **Beskriv konkurrerande och liknande system**. Vad gör dessa unika, vilka svagheter respektive styrkor har de, vilken målgrupp vänder de sig till? Försök att tänka brett och generellt (det kanske inte finns något annat system som är exakt samma som det du tänker göra); t.ex. hur löser användarna det problem du tänkt lösa i dagsläget?

https://vadfanskajaglagatillmiddag.nu/
Denna app slumpar fram ett recept (URL) baserat på om du önskar "vanlig" (ingen preferens) mat eller vegetariskt. 
Den verkar antingen skrapa från olika sidor, nämligen:
* koket.se
* landleyskok.se
* ica.se
* arla.se
eller slumpa ett recept ur en befintlig databas, på förhand fylld med receptlänkar.

**Styrkor**: Den har ett väldigt enkelt, intuitivt gränssnitt (fåtal knappar, tydligt koncept) och snabb responstid.
**Svagheter**: Den slumpar endast ett recept åt gången och man kan inte fylla i preferenser utöver vegetariskt (t.ex. fisk, fågel, nöt etc.) bl.a.

**Linas matkasse & HelloFresh**
Stora, välkända aktörer som erbjuder ett liknande koncept, men mer "komplett" och med betydligt större resurser.
**Styrkor:** Dessa aktörer erbjuder inte bara slumpade recept veckovis, man kan även välja efter kategori och preferens sett till råvaror. Man får sedan samtliga råvaror nödvändiga för rätterna levererade med tillagningsinstruktioner.
**Svagheter:** Det är en prenumerationsmodell som såklart kostar mycket mer än vad råvarorna (och leverans) i sig kostar, inte för alla plånböcker.

## Baskrav/Egenskaper/Features/Unique Selling Points

> Ett baskrav är ett krav på en hög nivå och innehåller inga detaljer, detaljerna kommer snarare i kravspecifikationen.

- Kan generera ett antal recept, ett till sju (veckosedel)
- Kan generera recept baserat på kategori (kött/veg)
- Kan generera recept baserat på kategori (vardagsrätt/helgrätt)
- Kunna undvika oönskade resultat - t.ex. liknande rätter flera dagar i följd

Framtida/önskade features
- Möjlighet att skapa en egen databas med maträtter/recept och slumpa fram maträtter från denna
- Kunna delspara ett antal recept, för att slumpa övriga på nytt

## Teknik

> I detta projekt för vi även in ett avsnitt kring tekniker du tänkt använda dig av, då detta är en viktig punkt i dessa projekt. Tekniker kan väljas utifrån tidigare erfarenhet, att man vill testa eller lära sig något, industristandard, tillgänglighet, etc. Teknik kan vara alltifrån val av programmeringsspråk, speciella API:er, ramverk, hårdvaruplattformar, servermjukvaror etc.

- JavaScript
- HTML/CSS
- Node.js
- Express
- PostgreSQL
- Nginx