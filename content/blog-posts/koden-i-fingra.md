:page/title Med koden i fingra
:blog-post/author {:person/id :person/christian}
:blog-post/published #time/ldt "2026-12-08T09:00:00"
:blog-post/tags [:produktivitet]
:blog-post/description

Stabilitet er så mye mer enn bakoverkompatibilitet. Det er også utgangspunktet
for varig kunnskap.

:blog-post/body

Sist vi [rekrutterte utvikler(e) til teamet
vårt](https://parenteser.mattilsynet.io/jobbe-med-oss/) hadde vi en liten
kodeoppgave i andregangsintervjuet: gjør det mulig å legge til en alternativ URL
for blogginnlegg på Parenteser, og når noen besøker den URL-en, så skal de
redirectes til den kanoniske URL-en.

For eksempel, om noen går til
[parenteser.mattilsynet.io/interpolasjon/](https://parenteser.mattilsynet.io/interpolasjon/)
så skal de ende opp på
[parenteser.mattilsynet.io/interpolering/](https://parenteser.mattilsynet.io/interpolering/).

Vi løste oppgaven som en parprogrammeringsøvelse der kandidaten skrev. Ikke bare
løste alle som var inne oppgaven med glans, men [en av
løsningene](https://github.com/Mattilsynet/parenteser/commit/3816992576e697a2804b38971c5041482ef00442)
gikk atpåtil rett i prod.

Med oss i intervjuet hadde vi en utvikler fra et annet team. Han var så imponert
over hva kandidatene hadde fått til - uten å slå opp noe som helst! Her kommer
de inn i et intervju, og blir bedt om å legge til funksjonalitet i en kodebase
de aldri har sett før. Og så får de det til uten å se på dokumentasjon, søke på
Stack Overflow, eller få noe annen hjelp annet enn litt velvillig guiding i
kodebasen fra oss i rommet. Hvordan er det mulig?

Clojure er et språk med lite syntaks og et stort standardbibliotek. Det er
revolusjonerende stabilt. Jeg kan huske én eneste [breaking
change](/bakoverkompatibilitet/) siden 2013. Det har noen interessante
konsekvenser.

Det store standardbiblioteket lar deg løse mange problemer uten biblioteker. Det
betyr at de fleste Clojure-utviklere kan standardbiblioteket inngående, og har
en delt forståelse for hvordan man løser en del problemer.

Stabiliteten har smittet over i økosystemet rundt, så bibliotekene våre er i
stor grad også stabile. Og fordi stabilitet er viktig for communityet bruker
folk i større grad de samme bibliotekene, i hvert fall på de mest grunnleggende
tingene. Enhver Clojure-utvikler kan lage en webserver med
[ring](https://github.com/ring-clojure/ring).

Etter å ha sittet i denne stacken i over ti år har jeg det meste jeg gjør til
daglig i fingra. Hvilket betyr at jeg helt komfortabelt kunne sittet en hel
arbeidsuke uten internett og fått laget masse greier i systemet vårt.

Som andre har vi selvfølgelig behov for å snakke sammen om design, sjekke opp
hvordan eksterne API-er fungerer, og finne ut av _hvorfor browseren gjør sånn
der_! Men i all hovedsak så trenger vi hverken dokumentasjon eller Stack
Overflow for å bygge funksjonalitet.

Fordi vi bygger systemet vårt rundt [funksjonell kjerne, imperativt
skall](/fk-is-101/) så er mesteparten av koden vi skriver funksjonell og tett på
domenet. Da føles det ikke som en belastning å skrive den koden for hånd.
Snarere tvert imot: Det er ren kos.
