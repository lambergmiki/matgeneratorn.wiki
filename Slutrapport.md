# Implementerat

Grundläggande funktionalitet (hänvisning till MG-01, MG-02, MG-04 & MG-06) är till stor del implementerad. I korta drag är det möjligt att:
* Slumpa fram sju st recept i form av en veckosedel (krav MG-01)...
    * ... där alla är unika (MG-06)
* Slumpa fram sju st unika recept baserat på en kategori (delkrav i MG-02)
* Få en veckosedel presenterad inom en rimlig tidsram (MG-04)
* Navigera på och använda applikationen på ett enkelt sätt (delkrav i MG-05)



# Vad som återstår

Samtliga punkter nedan hittas i #Roadmap i projektrepots README.

- MG-02: Filtrera på en eller <b>flera kategorier</b> & MG-03: Spara och delslumpa 
På förhand grundläggande funktioner som jag inte hann med inom tidsramen för kursen. Det var viktigt för mig att slutanvändaren skulle kunna filtrera på flera kategorier samtidigt (t.ex. en veckosedel bestående av vego och fisk <- en inte ovanlig dietpreferens). Det, men även möjligheten att spara ett antal recept från en slumpad omgång, för att sedan slumpa resterande igen, och på så sätt bygga ihop sin personliga veckosedel.

- MG-04: Snabb responstid
Lämplig att vidareutveckla, bl.a. genom att komprimera hämtade thumbnails innan dessa renderas - för att förkorta responstiden.

- MG-05: Användarvänligt gränssnitt
Media queries bör implementeras för att applikationen och dess gränssnitt ska passa mindre skärmar, bl.a. mobiltelefoner.


# Status i utvecklingsprocessen

Projektet levereras i ett grundläggande, fungerande skick, som beskrivet i #Implementerat.

Applikationen är tillgängliggjord på domänet matgeneratorn.se och har betatestats av flera användare.

Det kommer in en ström av feedback men min bedömning är att redan uppsatta issues i projektets README bör följas i samband med fortsatt utveckling. Med det sagt så är min avsikt att fortsätta utveckla appen efter fastställd roadmap.

# Teststatus

[Testspecifikation](https://github.com/lambergmiki/matgeneratorn/wiki/Testspecifikation)
[Testrapport](https://github.com/lambergmiki/matgeneratorn/wiki/Testrapport)


Alla tester för implementationer av krav KR1, KR2, KR3 och KR5 är godkända. Se Kravspecifikation/Product backlog och Testspecifikation.

De buggar som hittats vid testning under kursens gång finns beskrivna i Buggrapport.
Buggar som upptäcks framöver kommer läggas upp som issues på projektets GitHub-sida och hanteras därifrån.