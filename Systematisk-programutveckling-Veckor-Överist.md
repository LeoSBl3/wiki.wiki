# Vecka 50
Översikt

Den här veckan kommer vara ganska packad med ny information, men vi kommer ha en ganska praktisk orientering kring de olika punkterna vi behöver gå igenom.

Detta används väldigt mycket i ert framtida arbetsliv.

Vad är:
HTTP ("Hyper-text Transfer Protocol")
HTTPS ("Secure Hyper-text Transfer Protocol")
SSL - Secure Socket Layer - kryptering för säker kommunikation, ursprungligen använd i bland annat HTTPS
TLS - Transport Layer Security, efterträdare till SSL
HTTP ("Hypter-Text Transport Protocol") - ett protokoll som vi använder för webben
API "Application Programming Interface" - ett strikt protokoll för program att prata med andra program
REST "REpresentational State Transfer" - en sorts arkitektur ofta använd med API:er, relaterad till CRUD
CRUD (Create, Read, Update, Delete) - vanliga operationer för datahantering, som att lägga till, läsa/lista, uppdatera och ta bort användare
SOAP (historiskt "Simple Object Access Protocol") - inte längre lika populär, i stort sätt ersatt av REST, men vanligare i Java-miljöer än andra språk. SOAP används oftare i bank-miljöer. SOAP och REST är olika enkla att börja jobba med, men det ena passar bättre i vissa miljöer än andra. De löser lite olika sorters problem.
JSON  ("JavaScript Object Notation") - ett "dokumentformat" som innehåller data
YAML (historiskt "Yet Another Markup Language", numera "YAML Ain't Markup Language") - Som JSON fast annorlunda, används ofta i konfigurationsfiler
En webbserver
En applikationsserver
CSS (Cascading Style Sheets, ett "style sheet language")
XML ("Extensible Markup Language")
HTML och XHTML ("Hyper-text Markup Language" och en XML-variant av HTML)
JavaScript, ett programmeringsspråk som har sina rötter i att köra kod på klienten och inte på servern när det kommer till hemsidor
Andra sidor på LP:
Vad är versioner och Release notes?
Vad är 127.0.0.1? Vad är 8080?

Onsdag 15/12 13-16
Månadsmöte med Åsa
Vad gjorde vi förra veckan?
Uppföljning kodäventyr
Presentation: Java och webben
Uppgift: Hello World på webben med Java (till på torsdag)
Demo: Web Development Tools/Inspector i webbläsaren
Kod: https://github.com/zocom-bjorn-pettersson/SpringDemo01HelloWorld (både branch main och branch "feature-01-json-objects").

Torsdag 16/12 09-15
Hur gick det att göra Hello World på webben med Java?
Vad är ett API?
...

Fredag 17/12 09-15
Fortsättning från onsdag/torsdag
GitHub Pages


Läslänkar
https://www.w3schools.com/html/default.asp HTML - ett dokumentformat. Vad som finns med på en webbsida (formulär, rubriker, brödtext, länkar, listor, et cetera). Väldigt förlåtande - ger aldrig syntax-fel.
https://www.w3schools.com/css/default.asp CSS - för att styra hur webbsidor ser ut (färger, layout, textstorlek et cetera) - alltså hur vi sätter färg och form på det som är skrivet i HTML
https://www.w3schools.com/bootstrap5/index.php Bootstrap (länk till senaste versionen, 5) - utvecklat av Twitter för att göra en del av HTML- och CSS-arbetet enklare. Består av färdig HTML och CSS som vi kan ändra på istället för att skriva allt från grunden.
https://www.w3schools.com/js/default.asp JavaScript - kod som körs i användarens webbläsare istället för på vår server
https://www.w3schools.com/js/js_json_intro.asp JSON - sättet vi skriver våra meddelanden när vi använder vårt API. Går även att använda manuellt från terminalen.
https://www.w3schools.com/xml/default.asp XML - ett strukturerat dokumentformat, ursprungligen gjort för att transportera data. Jämför med HTML. XHTML är HTML+XML, som är mycket striktare än vanlig HTML. Jämför även med JSON.

Videolänkar

https://www.youtube.com/watch?v=xq09ow7RuZA REST vs SOAP | UNDERSTAND THEIR DIFFERENCES av Jelvix, 5 minuter


# Vad är versioner och Release notes?
Vad är en version?

En version är helt enkelt en stämpel på koden där vi berättar vad vi kallar den uppsättningen kod. Ett vanligt sätt att skriva versionsnummer är exempelvis 3.2.5, men det är inte det enda sättet vi kan skriva versionsnummer. 3.2 kan också vara ett versionsnummer. Eller bara 3.

Som jag sagt så många gånger så finns det väldigt många olika sätt att göra saker.

Vad har IntelliJ för versionsnummer och vad betyder deras versionsnummer?

Om jag öppnar IntelliJ och går till Help > About i menyn så står det så här:
IntelliJ IDEA 2021.2.1 (Ultimate Edition)
Build #IU-212.5080.55, built on August 24, 2021
Vid första anblick så tycker jag versionsnumret är ganska likt det vi sett i Ubuntu - versioner som "2020.10" eller "2021.04". Jag vet att Ubuntu släpper en ny version i april och oktober varje år, och att versionsnumret reflekterar det.

Hur IntelliJ gör vet jag inte direkt, men det skulle kunna vara så att det här är en version från första februari 2021, men det är bara en gissning. Så vad jag gjorde var att jag sökte efter "IntelliJ version number" men fick inte upp något speciellt. Så istället sökte jag efter "IntelliJ release notes" - anteckningar som brukar komma med nya versioner av program - för att se om jag hittade något då.

Vad jag hittade var en kategori på IntelliJ:s blog: https://blog.jetbrains.com/idea/category/releases/

Här ser vi ganska fort dessa inlägg:
IntelliJ IDEA 2021.2.2 Is Available Irina Maryasova September 14, 2021
IntelliJ IDEA 2021.2.3 is Available Irina Maryasova October 15, 2021
IntelliJ IDEA 2021.3 Is Out! Irina Maryasova November 30, 2021
Om vi jämför datum med versionsnummer ser vi ganska fort att de inte gör som Ubuntu gör. Det verkar bara vara första numret som är knutet till årtalet, det andra siffrorna betyder något annat.

Semantisk versionhantering

Bra källa med illustrationer: https://devopedia.org/semantic-versioning

Med semantisk versionhantering så håller vi oss till det tre delar av versionen, som 3.2.5.

Den första siffran, 3 i detta exempel, står för en stor förändring gentemot version 2
Den andra siffran, 2 i detta exempel, står för en mindre förändring mot version 3.1
Den tredje siffran, 5 i detta exempel, står för att det är den femte bugfixen i version 3.2
Om version 4 skulle komma så skulle de andra två talen "nollställas", och alltså bli 4.0.0. Upptäcks en bugg i version 4.0.0 skulle 4.0.1 komma ut. Det här händer ofta och den versionen brukar kunna komma ganska fort efter version 4.0.0.

Vi brukar även kalla 3 ovan för "major version", 2 för "minor version", och 5 för "bugfix" eller "patch".

Vad är en stor ändring?

En stor ändring brukar betyda att det påverkar de som använder vår kod. Ändringen i koden kan vara ganska liten i sig, men om det betyder att någon som använder vår kod (om vi exempelvis har skrivit ett API som andra använder sig av) behöver göra en ändring för att inte börja få felmeddelanden så kallar vi det en större ändring.

Exempel: Det går att lista alla filmer i vår filmdatabas genom att göra en GET-request till /list och få tillbaka ett svar i JSON-format som innehåller namnet på alla filmer vi har lagt in.

Vi gör en större ändring: Vi har bestämt oss för att på vår sida även ha en blogg. Vi kan lägga in det under /blog och inte påverka det vi gjort innan (vår filmdatabas), men det kanske ser lite konstigt ut om det ser ut så här:
/list -> Lista av våra filmer
/view/lion-king -> Vår beskrivning av filmen Lejonkungen
/blog/list -> En lista av alla våra blogginlägg 
/blog/view/2021-12-14-jag-såg-precis-lejonkungen-för-första-gången -> Ett blogginlägg
Det blir "renare" om vi då flyttar in det som har med filmerna till en egen "undersida" (sökväg, "sub-path") i API:et, så här (det i fetstil har ändrats):
/movies/list -> Lista av våra filmer
/movies/view/lion-king -> Vår beskrivning av filmen Lejonkungen
/blog/list -> En lista av alla våra blogginlägg 
/blog/view/2021-12-14-jag-såg-precis-lejonkungen-för-första-gången -> Ett blogginlägg
Men, konsekvensen av detta blir att om någon har skrivit ett program som förväntar sig att listan av filmer ligger under /list så kommer de börja få ett felmeddelande om att den sidan inte finns.

Vad vi då kan göra är att släppa en ny "major version" som ett sätt att tydligt göra det tydligt för användaren (som vet vad semantic versioning är) att det har skett en stor förändring.

Med Release notes (se mer nedan) kan vi beskriva vad användaren förväntas göra för att deras program ska fungera.

Vad vi gjort ovan är en "breaking change", en förändring som gör att annan kod slutar fungera.

Vad är en mindre ändring?

En mindre ändring är när vi lägger till saker ("en ny feature") utan att det gamla slutar fungera. Vi lägger in ny funktionalitet eller sidor utan att förändra det som fungerade tidigare i samma major version.

Vad är en bugfix eller patch?

Ibland upptäcker vi ett problem i koden. En del av koden ger inte användaren helt rätt saker. Kanske får vi av någon anledning upp en text om filmen Narnia när vi vill läsa om Lejonkungen? Då patchar - eller "lappar" - vi koden. Vi lagar den, och släpper en ny version.

Vad är Release notes?

Release notes är text skriven av oss utvecklare till våra användare som beskriver förändringarna i koden gentemot den förra versionen.

Exempel: https://blog.jetbrains.com/idea/2021/11/intellij-idea-2021-3/

Från version 15 av Java: https://www.oracle.com/java/technologies/javase/15-relnote-issues.html

Den senare här är kanske lite svårare att läsa, för att den är skriven till de som redan är väldigt insatta i Java. Men en sak som finns med där har någon annan snappat upp och skrivit en annan liten text om, utifrån en sak som finns med där, nämligen "text blocks": https://www.baeldung.com/java-text-blocks

Vad ni behöver tänka på

När ni kommer längre i ert utvecklingsarbete, ha koll på vilka versioner ni använder av program, och när ni skriver kod så uppmuntrar jag er att tänka på om den förändring ni gör är en stor förändring, en mindre förändring, eller en buggfix.

Öva gärna på att skriva release notes. Tips: Kolla din git-historik ("git log --pretty=oneline") för att se alla ändringar som har skett.

Version 1.0 brukar betyda "nu gör programmet allt det behöver göra för att vara användbart". Heter en version exempelvis 0.1 så kallas det ofta för en "alpha"- eller "beta"-release och brukar betyda att du borde förvänta dig att programmet inte alltid fungerar som det ska - helt enkelt att det fortfarande är under utveckling.

Ytterligare övning

Skriv ner namnet på 3-5 program du använder regelbundet. Försök sedan hitta release notes för det programmet. Kanske kan du lära dig om någon ny funktionalitet? Obs: Spel har också ofta release notes.

Ett spel som jag vet brukar ha oerhört utförliga release notes är ett spel som heter Factorio: https://wiki.factorio.com/Version_history - det finns även ofta youtube-videor som pratar om alla ändringar i detalj med bilder från spelet, före och efter ändringen.