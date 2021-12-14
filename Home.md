Welcome to the wiki wiki!
# Git
Git and branches
https://drive.google.com/file/d/1MIEOG1Fw0X_pov3ZHS_R9b8ZvRBa6UTU/view?usp=sharing
Git tutorial
https://www.w3schools.com/git/default.asp
Git cheat sheet
file:///C:/Users/a246849/Downloads/SWTM-2088_Atlassian-Git-Cheatsheet.pdf
https://git-scm.com/docs/git-commit

# Github

# WSL
Install WSL so you can have Linus on Win
https://docs.microsoft.com/en-us/windows/wsl/install
Open Window Power Shell as an administrator.
Downloading WSL will download Ubuntu and you'll have Linux on Windows
macOS already has Linux
https://drive.google.com/drive/folders/1sPWAhNF2Db4rTGvoR1_eS5rYtq5iJSWQ

# Linux
Vad är Linux?
https://zocom-bjorn-pettersson.github.io/slideshows/linux/
Linux command 
https://www.mediacollege.com/cgi-bin/man/page.cgi?topic=id
https://phoenixnap.com/kb/linux-commands-cheat-sheet
# Docker

**Docker command documentation **
https://docs.docker.com/engine/reference/commandline/image_pull/
**Docker cheat sheet**
https://www.docker.com/sites/default/files/d8/2019-09/docker-cheat-sheet.pdf
https://dockerlabs.collabnix.com/docker/cheatsheet/

**Vecka 47 - anteckningar docker, git, bash från onsdagsvideo + Dockerfile**
Git
Linux (bash)
Docker

Installera git i Ubuntu:
 sudo apt update (uppdatera listan av tillgängliga program att installera)
 sudo apt install git

Alternativt:
  Använd git-bash. Även docker-kommandon fungerar där.

På OSX:
  Antingen skapar du en ubuntu-container med docker som demonsterades i fredags, eller så använder du Terminal. Där kommer du inte ha apt-kommandot (som är en Debian/Ubuntu-grej) men du har både docker-kommandot och git-kommandot om de programmen är installerade.

Använd ssh för att klona repon, inte http, som visat i videon, när du använder git via terminalen.

Exempel:

Använd detta: git@github.com:zocom-bjorn-pettersson/JavaGitDockerDemo.git

Använd inte detta: https://github.com/zocom-bjorn-pettersson/JavaGitDockerDemo.git

Kommandon jag använde:
- git init
- git add
- git commit
- git commit -m "meddelande"
- git push
- git log

Finns även:
- git clone
- git pull
- git branch
- git rm
- git show

Om SSH:

SSH (Secure Shell) är ett protokoll och program som är till för att göra säkra anslutningar över nätverk. Den första versionen kom 1995, och föregångaren till SSH är telnet. En av de stora skillnaderna mellan SSH och telnet är att SSH-anslutningar är krypterade.

SSH används mycket ofta i Linux-miljöer, och används också ofta med Git.

Med SSH har du inget användarnamn, egentligen. Vad du har är en publik och en privat nyckel. Den publika nyckeln används för att kryptera information, och den privata används för att dekryptera information. Om du har den privata nyckeln har du rätt att logga in på platser.

- Den publika nyckeln får du dela med dig till vem som helst
- Den privata nyckeln ska du hålla hemlig

Vad vi ska göra är att generera ett nyckelpar - en privat och en publik nyckel.

Den privata kommer sparas på vår dator, och den publika kommer vi ladda upp på GitHub för att att autentisera oss mot GitHub.

Läs mer här: https://docs.github.com/en/authentication/connecting-to-github-with-ssh


Om docker:

Varför vill vi göra en image? En vanlig grej en kan höra vid programmeringsarbeten är "det fungerar på min dator". Ofta för att du kanske har en annan version av ett program än vad din kollega har. Ibland är det lätt att hitta - ibland inte. Med images så kan vi "skicka hela vår dator" till kollegan.

När vi skapar images så är det också väldigt explicit vad de innehåller. När vi skapar en egen image så listar vi exakt vad vi vill använda, så om någon annan vill återskapa din image så har de receptet.

I den här kursen kommer vi fokusera på att använda Docker som ett utvecklingsvertyg, men som vi tittat på förra veckan så används det också ofta i produktionsmiljöer. Det kommer ni gå in på mer i framtida kurser.

Kommandon jag använde:
- docker build -t namnetpåminimage . (Kräver att du har en Dockerfile)
- docker run minimage
- docker run --rm minimage
- docker tag minimage bjocom/minimage:0.1
- laddade upp via Docker Desktop
- ladda ner till din dator med docker pull bjocom/minimage:01

Glosor:
- jar
- image
- container

Git - Hur gör vi följande saker?
- Skapar ett nytt git-repo
- Laddar ner ett repo för första gången
- Laddar ner uppdateringar
- Laddar upp uppdateringar
- Skapa en commit
- Lägga till en ny fil i versionshanteringen
- Ta bort en fil från versionshanteringen
- Fråga: Kan vi permanent ta bort något från git? Vad händer om jag råkar lägga in ett lösenord i git?

Linux, bash:
- Hur kollar jag vem jag är inloggad som?
- Hur tar jag reda på vilken mapp jag är inne i just nu?
- Hur listar jag innehållet i en mappen jag står i?
- Hur listar jag innehållet i en specifik mapp? Typ /etc?
- Vad är /etc?
- Hur skapar jag en ny mapp?
- Hur listar jag innehållet i en mapp med mer detaljerad information?
- Vad är namnet på vanliga textredigerare som fungerar i terminalen?
- Vad är stdin, stdout, pipe och redirect? (Hint: Handlar om <, >, >>, | et cetera)
- Tips på sida om att skriva shellscript för att undvika vanliga fel: http://mywiki.wooledge.org/BashPitfalls

Introduktion till Linux från Ubuntu: https://ubuntu.com/tutorials/command-line-for-beginners#1-overview
Väldigt bra genomgång om att skapa filer, mappar och att navigera i filsystemet: https://ubuntu.com/tutorials/command-line-for-beginners#4-creating-folders-and-files

Min Dockerfile i presentationen:

Se videon om hur du skapar jar-filen. Det är inne i File > Project Structure > Artifacts och välj JAR. Sedan Build > Artifacts.

FROM openjdk:16

COPY out/artifacts/JavaGitDockerDemo_jar/JavaGitDockerDemo.jar /opt/JavaGitDockerDemo.jar
WORKDIR /opt

CMD java -jar JavaGitDockerDemo.jar