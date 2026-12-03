:page/title Jeg skriver, altså tenker jeg
:blog-post/author {:person/id :person/christian}
:blog-post/published #time/ldt "2026-12-03T08:00:00"
:blog-post/tags [:ai :autonomi]
:blog-post/description

Å sette ut skrivinga kan spare oss for litt tid på kort sikt, men betaler vi med
vår evne til å fokusere og tenke?

:blog-post/body

Legekontorer kan nå ta i bruk en liten mikrofon som tar opp og produserer korte
skriftlige sammendrag av konsultasjoner. Lovnaden er at legen skal fokusere på å
være lege, ikke sekretær. Det høres flott ut, men hva er det vi egentlig sparer
bort?

Jeg snakket nylig med en lege som aktivt har valgt å ikke bruke denne
mikrofonen, fordi han opplevde at den gjorde ham til en _dårligere_ lege. Hans
prosess var omtrent sånn:

- Fokuser på pasienten under konsultasjonen
- Noter noen få nøkkelord underveis
- Skriv et kort sammendrag i etterkant

For at denne prosessen skal fungere må legen være fullt fokusert mens pasienten
er i rommet. Når han skriver sammendraget bearbeider hjernen konsultasjonen på
nytt. Det fører ofte til nye idéer. Hjernen gjør noen nye koblinger, og
plutselig blir det lagt til en ekstra blodprøve, eller kanskje legen ringer
pasienten for et oppfølgingsspørsmål. Det er mye godt legearbeid i å skrive det
sammendraget.

Så ja, å gi denne jobben til en datamaskin sparer deg for litt tid. Men ikke
uten å redusere kvaliteten på arbeidet. Hvor mye lettere er det ikke å la
tankene fly under konsultasjonen når du vet at samtalen allikevel blir tatt opp
og ryddig oppsummert?

----

Jeg er ikke lege. Men folk i min bransje ivrer også etter å sette ut
skrivejobben sin til maskinene. Og klart, hvis du må skrive mye kode, og særlig
mye irrelevant kode (såkalt "boilerplate") for å levere funksjonalitet, så er
det sikkert noe tid å spare her. Men til hvilken pris?

Teamet mitt jobber svært brukernært. Vi har gjort grundig innsiktsarbeid. Vi har
lagt masse arbeid i datamodell og grunnmur. Vi utarbeider løsninger i et
tverrfaglig team. Vi snakker daglig med brukerne våre.

Til tross for alt forarbeidet dukker det stadig opp små avklaringer når vi
implementerer ny funksjonalitet. Noen problemstillinger krystalliserer seg ikke
helt før koden tvinger deg til å håndtere alle de _fire_ utfallene i en gitt
situasjon, og ikke bare de tre teamet har diskutert opp og ned.

Kode levner ikke rom for uavklarte spørsmål. Å uttrykke seg i kode krever at
tvilen ryddes av banen. Noen ting er helt mulig å få til, men er allikevel en
dårlig idé. Det blir ofte synlig i koden på en måte som en designskisse kan feie
litt under teppet.

Detaljene i koden informerer valgene vi tar i produktet vi bygger. Men du må
lytte for å plukke opp signalene som kommer. Og hvis du får 1000 maskingenererte
linjer kode i fleisen tror jeg ikke du er fininnstilt på å plukke opp subtile
beskjeder fra linje 372 og 373.

[Å skrive er å
tenke](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2023.1219945/full).
Gir vi fra oss skrivinga sparer vi oss til fant. Vi mister viktig friksjon som
hjelper oss å lage bedre systemer, og vi går glipp av viktige signaler om både
funksjonalitet, kvalitet og arkitektur. Det er ikke mulig å være en god og
påskrudd systemutvikler uten å ha henda i koden.
