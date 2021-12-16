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

# Vad är 127.0.0.1? Vad är 8080?
Det här är en mycket ytlig beskrivning.

IP-adresser

127.0.0.1 är en IP-adress, men en något speciell IP-adress. Den IP-adressen pekar alltid på  "localhost", eller "din egna dator".

IP-addresser används för att datorer ska kunna kommunicera på nätverk.

DNS, eller "Domain Name System", är ett sätt att knyta någonting som är läsbart av människor till IP-adresser. I Linux finns ett kommando som heter "dig" som du kan använda för att se vad en domän har för har för IP-adress. En domän kan exempelvis vara aftonbladet.se.

bjorn@LAPTOP-VCMMV9IR ~> dig aftonbladet.se

; <<>> DiG 9.16.1-Ubuntu <<>> aftonbladet.se
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 34440
;; flags: qr rd ad; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
;; WARNING: recursion requested but not available

;; QUESTION SECTION:
;aftonbladet.se.                        IN      A

;; ANSWER SECTION:
aftonbladet.se.         0       IN      A       13.49.132.198

;; Query time: 30 msec
;; SERVER: 172.28.176.1#53(172.28.176.1)
;; WHEN: Tue Dec 14 11:48:35 CET 2021
;; MSG SIZE  rcvd: 62

Här, under "ANSWER SECTION", ser vi att aftonbladet.se har IP-adressen 13.49.132.198.

Ett annat, kanske lättare sätt, att få fram en IP-adress är att använda ett kommando som heter "ping". Det är egenligen till för att testa om vi har nätverksåtkomst till en speciell IP-adress.

bjorn@LAPTOP-VCMMV9IR ~ [1]> ping slashdot.com
PING slashdot.com (204.68.111.106) 56(84) bytes of data.
64 bytes from 204.68.111.106 (204.68.111.106): icmp_seq=1 ttl=43 time=157 ms
64 bytes from 204.68.111.106 (204.68.111.106): icmp_seq=2 ttl=43 time=160 ms
64 bytes from 204.68.111.106 (204.68.111.106): icmp_seq=3 ttl=43 time=157 ms
64 bytes from 204.68.111.106 (204.68.111.106): icmp_seq=4 ttl=43 time=161 ms
64 bytes from 204.68.111.106 (204.68.111.106): icmp_seq=5 ttl=43 time=156 ms
64 bytes from 204.68.111.106 (204.68.111.106): icmp_seq=6 ttl=43 time=156 ms
64 bytes from 204.68.111.106 (204.68.111.106): icmp_seq=7 ttl=43 time=157 ms
^C
--- slashdot.com ping statistics ---
7 packets transmitted, 7 received, 0% packet loss, time 6390ms
rtt min/avg/max/mdev = 155.687/157.660/160.586/1.647 ms

Här pingade jag slashdot.com (en nyhetssite om IT-grejer som funnit sedan 90-talet) och avbröt efter 7 paket med ^C. Jag skulle pinga aftonbladet.se men det verkar som att aftonbladet.se blockerar ping. Sånt händer ibland. Testa själv och jämför.

Så här såg det ut när jag försökte pinga aftonbladet.se:

bjorn@LAPTOP-VCMMV9IR ~> ping aftonbladet.se
PING aftonbladet.se (13.49.132.198) 56(84) bytes of data.
^C
--- aftonbladet.se ping statistics ---
9 packets transmitted, 0 received, 100% packet loss, time 8322ms

Efter några sekunder när det inte verkade hända någonting tryckte jag ^C för att avbryta, och fick svaret att 9 paket hade skickats och att 100% av dem inte kom fram. Oavsett - om det är IP-adressen vi vill få fram så kan vi ändå se vad aftonbladet har för IP-adress på andra raden.

Portar - 8080

Vad är portar? När datorer pratar med varandra så görs det en nätverksanslutning till en IP-adress, men vi måste även veta vilken port vi vill komma åt.
HTTP använder port 80
HTTPS använder port 443
SSH använder port 22
Vi behöver vanligtvis inte ange vilken port vi vill ansluta för att programmet vet oftast vilken port vi ska ansluta till, men när vi skriver http://127.0.0.1:8080 så säger vi till att vi vill gå till port 8080 på localhost och använda oss av HTTP-protokollet.

Skriver vi bara http://127.0.0.1 så kommer det försöka göras en anslutning till port 80 på localhost, men då vi inte har något program som lyssnar på den porten på vår dator så kommer den visa en felsida istället.

Port 8080 och port 3000 används ofta när vi utvecklar och testar göra program för webben. Det är egentligen ingenting speciellt med de portarna - det är bara något som blivit vanligt att använda.

Om du kollar filen /etc/services så kan du se en lång lista över vilka portar som är reserverade till för olika tjänster. Kan du hitta port 80, 443 och 22 i den listan?

Vad är port 5432 och 3306? (hint till er nästa kurs)

Portar och Docker

Med docker så har vi några gånger skrivit så här:

docker run -p 8080:8080 namn-på-image

Vad vi säger då är att vi vill knyta port 8080 på 127.0.0.1 till port 8080 i vår container. Om du istället skriver 8081:8080 så behöver du gå till http://127.0.0.1:8081 för att se port 8080 i din container. Det här kommer ni använda mycket mer senare under er utbildning när ni använder flera containers.

Om du skippar att skriva -p 8080:8080, så här:

docker run namn-på-image

Så kommer det inte göras någon "knytning", och om du går till http://127.0.0.1:8080 så kommer den ge dig ett felmeddelande.

IP-addresser och interface

Ett nätverksinterface är till exempel ditt wifi eller din nätverksport (som för nätverkssladd) på din dator, men det finns även "virtuella" interface, som lo eller "loopback". Det är på detta loopback-interface som adressen 127.0.0.1 finns.

I linux finns det ett kommando som heter ip som används för att göra alla möjliga nätverksinställningar, som vilka IP-adresser vi har på interface och vad vi har för routes.

Kommandot ip a visar IP-adresserna vi har på alla våra interface.

Linux

bjorn@LAPTOP-VCMMV9IR ~> ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: bond0: <BROADCAST,MULTICAST,MASTER> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether fa:01:80:03:d2:a1 brd ff:ff:ff:ff:ff:ff
3: dummy0: <BROADCAST,NOARP> mtu 1500 qdisc noop state DOWN group default qlen 1000
    link/ether 1e:b5:33:1a:8b:b7 brd ff:ff:ff:ff:ff:ff
4: tunl0@NONE: <NOARP> mtu 1480 qdisc noop state DOWN group default qlen 1000
    link/ipip 0.0.0.0 brd 0.0.0.0
5: sit0@NONE: <NOARP> mtu 1480 qdisc noop state DOWN group default qlen 1000
    link/sit 0.0.0.0 brd 0.0.0.0
6: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:68:62:93 brd ff:ff:ff:ff:ff:ff
    inet 172.20.105.14/20 brd 172.20.111.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe68:6293/64 scope link
       valid_lft forever preferred_lft forever

På Windows har vi ett kommando som heter ipconfig. Med ipconfig /all kan vi få upp liknande information:

C:\Users\Björn Pettersson>ipconfig /all

Windows IP Configuration

   Host Name . . . . . . . . . . . . : LAPTOP-VCMMV9IR
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No
   DNS Suffix Search List. . . . . . : admin.jenseneducation.se

Ethernet adapter Ethernet:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Realtek PCIe GbE Family Controller
   Physical Address. . . . . . . . . : BC-E9-2F-B5-B3-CA
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Local Area Connection* 1:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter
   Physical Address. . . . . . . . . : 8E-C8-4B-E1-EF-B7
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Local Area Connection* 2:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Microsoft Wi-Fi Direct Virtual Adapter #2
   Physical Address. . . . . . . . . : CE-C8-4B-E1-EF-B7
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : admin.jenseneducation.se
   Description . . . . . . . . . . . : Realtek RTL8821CE 802.11ac PCIe Adapter
   Physical Address. . . . . . . . . : 8C-C8-4B-E1-EF-B7
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::199a:be5:1ef6:a33f%20(Preferred)
   IPv4 Address. . . . . . . . . . . : 10.80.84.23(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.248.0
   Lease Obtained. . . . . . . . . . : Thursday, 16 December 2021 08:58:14
   Lease Expires . . . . . . . . . . : Thursday, 16 December 2021 17:35:18
   Default Gateway . . . . . . . . . : 10.80.80.1
   DHCP Server . . . . . . . . . . . : 10.143.32.101
   DHCPv6 IAID . . . . . . . . . . . : 193775691
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-26-5E-FC-4D-BC-E9-2F-B5-B3-CA
   DNS Servers . . . . . . . . . . . : 10.143.32.101
                                       10.143.32.100
   Primary WINS Server . . . . . . . : 192.168.0.23
   Secondary WINS Server . . . . . . : 192.168.0.36
   NetBIOS over Tcpip. . . . . . . . : Enabled

Ethernet adapter vEthernet (WSL):

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter
   Physical Address. . . . . . . . . : 00-15-5D-89-43-F6
   DHCP Enabled. . . . . . . . . . . : No
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::bdd3:85ee:95bb:ae3d%42(Preferred)
   IPv4 Address. . . . . . . . . . . : 172.20.96.1(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.240.0
   Default Gateway . . . . . . . . . :
   DHCPv6 IAID . . . . . . . . . . . : 704648541
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-26-5E-FC-4D-BC-E9-2F-B5-B3-CA
   DNS Servers . . . . . . . . . . . : fec0:0:0:ffff::1%1
                                       fec0:0:0:ffff::2%1
                                       fec0:0:0:ffff::3%1
   NetBIOS over Tcpip. . . . . . . . : Enabled

OSX

På OSX så finns det ett kommando som heter ifconfig, som du kan köra i programmet Terminal.

hosts-filen

I Linux:

cat /etc/hosts

I Windows (i Kommandotolken)

C:\Windows\system32\notepad.exe c:\Windows\System32\drivers\etc\hosts

Den här filen är som en "lokal DNS-konfiguration". Här kan du lägga in rader som denna:

127.0.0.1 katter.internet

Och om du sedan öppnar webbläsaren och skriver in http://katter.internet så kommer den kolla om katter.internet finns i din hostsfil - och när den gör det så vet den att den ska ansluta till IP-adressen 127.0.0.1.