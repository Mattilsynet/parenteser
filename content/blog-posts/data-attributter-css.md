:page/title Data-attributter i CSS
:blog-post/author {:person/id :person/christian}
:blog-post/published #time/ldt "2026-12-01T10:19:15.110153"
:blog-post/tags [:html :css :designsystem]
:blog-post/description

Tailwind har gjort oss immune mot å teppebombe HTML med klasser, men noen ganger
er data-attributter en bedre løsning.

:blog-post/body

Hadde du spurt meg for et par år siden hvordan man skal sette sammen CSS for et
designsystem ville jeg sagt:

1. Ikke style elementer direkte: ingen ukvalifiserte tagnavn i selectors
2. Bruk unike klassenavn
3. Baser alle selectors på `class`-attributtet

Det første prinsippet står seg. Hvis det skal være mulig å gradvis ta i bruk et
designsystem kan det ikke ha med seg endringer du ikke kan opte ut av. Unike
klassenavn er nødvendig av samme grunn. Her er det flere veier til mål.

Det å basere alle selectors på `class`-attributtet derimot, er ikke et like
tidløst råd. Det lærte jeg da [Eirik
Backer](https://no.linkedin.com/in/eirikbacker) kom til Mattilsynet for å lage
designsystem.

Før jeg traff Eirik ville jeg ha laget en knapp på denne måten:

```html
<button class="btn btn-primary btn-sm btn-warn">Trykk</button>
```

Altså, på Tailwind/DaisyUI-måten. Alt er en klasse. Og for all del, det er ikke
helt gæernt. Men se hvordan Eirik løste samme oppgave:

```html
<button class="button"
        data-variant="primary"
        data-size="sm"
        data-color="warn">
  Trykk om du tør!
</button>
```

Dette er en bedre løsning.

Klassen forteller oss hva slags visuelt element dette er. Data-attributtene
velger variant, størrelse og farge. Ja, attributtene tar litt mer plass, men det
leser bedre.

Den viktigste forbedringen er at det blir umulig å gjøre motstridende valg. Det
er for eksempel ikke mulig å gjøre denne feilen:

```html
<button class="btn btn-primary btn-secondary">Klikk</button>
```

Hva slags knapp blir dette? Vel, det kommer an på hvordan CSS-fila er
strukturert. Lykke til!

Du kan også bruke de samme data-attributtene til å uttrykke de samme valgene på
tvers av helt forskjellige komponenter. `data-size` setter alltid størrelse, og
valgene er alltid de samme. `data-color` kan brukes til endre fargepaletten på
de fleste elementene.

Når du har lært å lage en knapp har du også lært hvordan du kan justere de aller
fleste andre elementene i designsystemet. Vakkert.
