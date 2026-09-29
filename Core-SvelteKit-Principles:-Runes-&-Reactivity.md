# Lose Your Head - The Client Case

## Core SvelteKit Principles: Runes & Reactivity

Over hoe in SvelteKit websites server-side first worden opgebouwd, en hoe je die vervolgens enhanced met reactivity via runes.

Progressive enhancement helpt de eindgebruiker: die krijgt een website die altijd werkt, ook op een trage verbinding, een oud device, als JavaScript faalt of niet wordt ondersteund.

Progressive enhancement helpt bij na te denken over wat server-side first hoort te gebeuren (forms, data, navigatie, url, etc) en wat vervolgens als enhancement kan worden toegevoegd aan de client.

### Aanpak

Jullie onderzoeken hoe bestaande FDND projecten werken met én zonder client-side JavaScript, en passen dat vervolgens toe op jullie eigen project. Dat doen we in twee stappen:

1. Onderzoek met AI server-side first en Progressive Enhancement in SvelteKit
2. Server-side first bouwen en vervolgens enhancen met reactivity en runes

### 1. Onderzoek met AI server-side first & Progressive Ehancement in SvelteKit

SvelteKit is zo ontworpen dat pagina's en formulieren ook zonder client-side JavaScript kunnen werken: navigatie via echte <a> links, formulieren via `POST-requests` of `GET-requests`. JavaScript voegt daarna snelheid en interactiviteit toe (client-side routing, optimistic UI, reactivity), maar is niet verplicht om de core functionality te laten werken.

Reactivity in Svelte 5 wordt geregeld met runes (bijvoorbeeld; `$props()`, `$state()`, `$derived()` en `$effect()`). Reactivity is puur client-side gedrag: het bepaalt hoe de UI reageert ná het laden van client-side JavaScript.

Bij het eigen maken van een framework kan het ingewikkeld zijn grip te krijgen op deze onderliggende principes. Vandaag ga je met je team onderzoek doen naar hoe je met SvelteKit volgens het Progressive Enhancement principe je website server-side first kan opzetten en vervolgens kan enhancen met client-side JavaScript (Reactivity). Hierbij ga je onder andere gebruik maken van large language models (LLM), dit zijn AI-modellen die getraind zijn op een dataset met voorbeelden met als doel waarschijnlijke antwoorden te genereren op basis van een prompt.

Het is belangrijk dat je oefent met prompt engineering. Een eenvoudige prompt geeft simpelweg slechte resultaten, een regel die de opleiding SMP hanteert is: shit in, shit out. Dit past niet bij de kwaliteit die wij nastreven als het gaat om Frontend code!
Door het toevoegen van extra context wordt het resultaat stukken beter maar dan nog moet je dingen nalopen op feitelijke correctheid, dit doe je door voorbeelden uit te proberen, op te zoeken of te vergelijken met de officiële SvelteKit documentatie.

Bekijk deze prompt: _"Waarom werkt deze filter functie niet zonder JavaScript?"_ Een zeer eenvoudige prompt waarbij je waarschijnlijk een algemeen, weinig bruikbaar antwoord terugkrijgt. Door het toevoegen van rol oriëntatie, context, beperkingen en acties wordt het resultaat beter.

Bekijk ter vergelijking eens de volgende prompt: _"Je bent senior Frontend Developer met een passie voor toegankelijkheid en progressive enhancement. Hieronder staat de code van een filter component in SvelteKit dat items filtert op categorie. Zonder JavaScript werkt het filter niet. Analyseer welke regels code hiervoor verantwoordelijk zijn, leg uit waarom dit gebeurt, en beschrijf hoe dit opgelost kan worden volgens het principe van progressive enhancement, bijvoorbeeld met een querystring en een load functie. [voeg relevante code uit de betreffende repository toe]"_

Zie je het verschil? In het tweede voorbeeld is een rol opgenomen (senior frontend developer) met een specifieke voorkeur (passie voor toegankelijkheid en progressive enhancement). Het is specifiek (SvelteKit, filteren op categorie, progressive enhancement) en bevat concrete acties (code analyseren, oorzaak benoemen, oplossing beschrijven).

**Nota Bene: het is belangrijk in je achterhoofd te houden dat in feite alles wat een LLM genereert hallucinatie is en dus op feitelijke waarheid gecontroleerd moet worden.**

**🛠️ Opdracht 1 (60 min)**

Bekijk in teams de volgende drie FDND projecten:

- https://africanair.org/ - [repo](https://github.com/fdnd-agency/africanair.org)
- https://footguard.dev.fdnd.nl/ - [repo](https://github.com/fdnd-agency/footguard) (gebruik de test login)
- https://toolgankelijk.dev.fdnd.nl/ - [repo](https://github.com/fdnd-agency/toolgankelijk) (gebruik de test login)

1. Open elke website twee keer: één keer normaal, één keer met JavaScript uitgeschakeld in de browser.
2. Loop per project de belangrijkste interactieve features na (navigatie, filters, formulieren, zoeken, favorieten/like-knoppen, paginering, modals, etc.) en noteer in een tabel: welke features werken wél en welke niet werken zonder JS.
3. Zoek, voor de features die het níet doen, met hulp van de [AI Chat van de HvA](http://aichat.hva.nl/) per feature uit **waarom** (door welke code) het niet werkt, en **hoe** dit opgelost zou kunnen worden volgens het principe van progressive enhancement.
4. Schrijf op het whiteboard per feature de **wat**, **waarom** en **hoe** én de bijbehorende prompts op.

### 2. Server-side first bouwen en vervolgens enhancen met reactivity en runes

Voordat je een component enhanced, ofwel reactief maakt, zorg je ervoor dat het eerst server-side goed werkt. In SvelteKit forceer je dit door client-side rendering (en dus hydration) voor een route uit te zetten:

```js
// +page.server.js
export const csr = false;
```

Zolang deze regel erin staat, moet de pagina volledig werken op basis van server-rendering en normale form submits. Dit dwingt je om de logica in `load()`, form `actions`, en server-side redirects te zetten in plaats van in client-side state.

**🛠️ Opdracht 2 (120 min)**
1. Kies uit je eigen project één interactief component, bestaand of nieuw (bijv. een filter, een like-knop, een zoekveld, een formulier, een comment-sectie).
2. Zet in de bijbehorende route `export const csr = false` in `+page.server.js`.
3. Bouw of herbouw het component zó dat het volledig server-side werkt:
   - Schrijf semantische HTML
   - Schrijf baseline CSS
   - Gebruik een `<form>` met een `action` in `+page.server.js` voor elke POST interactie.
   - Gebruik een `<form>` met een `goto()` en `URLSearchParams` voor elke GET interactie.
   - Laad de benodigde data via `load()` in `+page.server.js` of `+page.js`.
   - Test dit door de pagina te herladen zonder dat er iets stuk gaat: elke actie moet een normale page (re)load triggeren en het juiste resultaat tonen.
4. Enhance het component eerst met CSS
5. Werkt het component naar behoren server-side? Verwijder dan `export const csr = false` en enhance het component stap voor stap:
   - Voeg `use:enhance` toe aan je `<form method="POST">` voor progressive enhancement (voorkomt full page reload, blijft werken als JS faalt).
   - Voeg waar nodig reactivity toe met runes (`$state`, `$derived`) voor directe feedback (bijv. optimistic UI, een teller, een toggle-state) zonder dat de server-functionaliteit verloren gaat.
   - Gebruik `$effect` alleen waar het echt nodig is (bijv. een externe library initialiseren) — niet als vervanging voor `load()` of form actions.
6. Noteer in je learning journal: wat deed je component vóór de enhancement (server-only), en wat voegt de JS-laag concreet toe?

#### Extra bronnen

- [Deeltaak Progressive Enhancement](https://github.com/fdnd-task/progressive-enhancement/blob/main/docs/INSTRUCTIONS.md)
- [web.dev: Learn Progressive Enhancement](https://web.dev/learn/design/progressive-enhancement/)
- [SvelteKit: Progressive enhancement](https://svelte.dev/docs/kit/form-actions#Progressive-enhancement)
- [SvelteKit: Page options - csr](https://svelte.dev/docs/kit/page-options#csr)
- [SvelteKit: Hydration](https://svelte.dev/docs/kit/glossary#Hydration)
- [Svelte 5: $state rune](https://svelte.dev/docs/svelte/$state)
- [Svelte 5: $derived rune](https://svelte.dev/docs/svelte/$derived)
- [Svelte 5: $effect rune](https://svelte.dev/docs/svelte/$effect)
- [How to Use LLMs as a Coding Assistant (The Prompt Engineer's Way)](https://freedium.cfd/https://medium.com/design-bootcamp/how-to-use-llms-as-a-coding-assistant-the-prompt-engineers-way-f3fa8ea3aa2c)
- Leer meer over het maken van goede prompts via [Prompt Engineering Guide](https://www.promptingguide.ai/)

### ✒️ Leervragen

Zet de antwoorden in je learning journal:
1. Wat is progressive enhancement in je eigen woorden, en waarom past dit bij SvelteKit?
2. Welke van de vijf onderzochte FDND projecten had de meeste problemen zonder JavaScript, en wat was daarvan de technische oorzaak?
3. Wat is het verschil tussen state die je met runes bijhoudt en state/data die via `load()` en form `actions` loopt?
4. Hoe hielp het bouwen met `csr = false` je om betere keuzes te maken in je eigen component?
5. Hoe kan je AI gebruiken om principes en best-practices van een framework te ontdekken?

<!--

Over het opzetten van het raamwerk voor jouw website en het onderzoeken van principes en best-practices van het SvelteKit framework.

Verplaatsen van reactivity en runes van sprint 13
- Je hebt een keer iets gehoord over runes in Svelte
- Je hebt de reactivity hack in werking gezien en kunt die copy-pasten als dat nodig is
- Je hebt een voorbeeld gezien van werken met gebruikersdata dmv. forms en actions


### Aanpak

Bij het opstarten van een website in een nieuw framework is het belangrijk zo snel mogelijk een raamwerk voor verdere ontwikkeling neer te zetten. Veel bedrijven hebben hier een standaard *boilerplate* voor (denk even terug aan de we<3web sessie met Martijn Nieuwenhuizen).

#### 1. Raamwerk voor jouw applicatie (60 min / tot 14:30u)

We gaan in 45 minuten minimaal het raamwerk voor jouw site opzetten in een uitgebreide *pair-programming* setting, een manier van werken uit de eXtreme Programming methodiek. Lees eerst de hele instructie door (5 mins) en ga daarna aan het werk.

1. Verdeel de volgende rollen in je team: lead, driver, navigator. (als er maar 2 personen zijn neemt de navigator de taken van de lead over)
2. De **lead** opent de laptop en zoekt de eerder gemaakte sitemap er bij, neemt deze snel over op het whiteboard en doet de laptop weer dicht. 
3. De **navigator** gaat met de lead in gesprek en bepaalt welke pagina’s dynamisch worden opgebouwd. (lees: de pagina’s waar data uit directus wordt gebruikt)
3. De **driver** opent de laptop, maakt op Github een feature branch genaamd `feature/raamwerk` en *pull*ed of *clone*d de laatste versie naar de lokale omgeving.
4. De **lead** bepaalt de volgorde van aanmaken van routes voor alle pagina’s in de sitemap. Eventuele `[slug]` routes bewaar je tot het laatst.
5. De **navigator** vertelt de driver wat de volgende stap is, maak de instructie zo simpel mogelijk en splits taken op in enkelvoudige handelingen, bijvoorbeeld: *Maak een map aan met de naam `about`*, wacht tot dit klaar is. Daarna *Maak een bestand aan met de naam `+page.svelte`* en wacht weer. Als het een dynamische pagina is zeg je vervolgens *Maak een bestand aan met de naam `+page.server.js`* en wacht tot het klaar is. Kijk mee op het scherm of alle stappen goed worden uitgevoerd en help bij eventuele foutjes, probeer hierbij de driver niet in de weg te zitten maar te begeleiden.
6. De **driver** volgt alle aangereikte stappen en vraagt extra uitleg als een instructie onduidelijk is. De focus is de taak die je op dit moment uitvoert, je hoeft niet na te denken over de grotere structuur van de applicatie.
7. De **lead** houdt op het whiteboard bij welke routes gemaakt zijn en welke afgerond zijn door deze in te kleuren. Ga door met stap [4/5/6] tot alle pagina’s in het raamwerk zijn opgenomen.
8. De **driver** doet een commit met een passende commit message en voert een *pull-request* naar de *dev-branch* uit.
9. De **lead** doet ondertussen de laptop open, checkt of de mappen en bestanden in het *pull-request* op de juiste manier zijn toegevoegd, accepteert het request en *merged*.

*ProTip: Als je al klaar bent met het raamwerk kan je deze oefening aan de hand van een breakdown chart op je `+layout.svelte` HTML structuur. Als dat ook al klaar is kan je in principe iedere taak uit het projectboard oppakken en op deze manier uitwerken.*

#### 2. SvelteKit principes (75 min / tot 16:15)

Bij het omarmen of eigen maken van een framework kan het ingewikkeld zijn grip te krijgen op de onderliggende principes. Vandaag ga je met je team onderzoek doen naar SvelteKit principes en best-practices. Hierbij gaan we onder andere gebruik maken van large language models (LLMs), dit zijn AI-modellen die getraind zijn op een dataset met voorbeelden met als doel waarschijnlijke antwoorden te genereren op basis van een prompt.

Het is belangrijk dat je hierbij oefent met *prompt engineering*. Een eenvoudige prompt geeft simpelweg slechte resultaten, een regel die de opleiding SMP hanteert is: *shit in, shit out*. Door het toevoegen van extra context wordt het resultaat stukken beter maar dan nog moet je dingen nalopen op feitelijke correctheid, dit doe je door voorbeelden uit te proberen, op te zoeken of te vergelijken met de officiële SvelteKit documentatie.

Bekijk deze prompt: “Maak een login systeem in SvelteKit.” Een zeer eenvoudige prompt waarbij je waarschijnlijk een simpel formulier wat niet precies doet wat je nodig hebt terug krijgt. Door het toevoegen van rol oriëntatie, context, beperkingen en acties wordt het resultaat beter.

Bekijk ter vergelijking eens de volgende prompt: “Je bent senior Frontend Developer met een passie voor toegankelijkheid en progressive enhancement. Bouw een login systeem voor SvelteKit gebaseerd op runes. Gebruik magic-link login voor authenticatie en JWT tokens als authenticatie gelukt is. Geef een leesbare opvallende foutmelding als het inloggen niet lukt. Redirect naar / op het moment dat inloggen is gelukt.”

Zie je het verschil? In het tweede voorbeeld is een rol opgenomen (senior frontend developer) met een specifieke voorkeur (passie voor toegankelijkheid en progressive enhancement). Het is specifiek (SvelteKit met runes, magic-link login, JWT tokens) en bevat concrete acties (foutmelding en redirect).

*Nota Bene: Het is belangrijk in je achterhoofd te houden dat in feite alles wat een LLM genereert hallucinatie is en dus op feitelijke waarheid gecontroleerd moet worden.*

1. Zoek op het web naar 10 SvelteKit principes of best-practices. Gebruik daarvoor in ieder geval [Le Chat van Mistral](https://chat.mistral.ai/chat), [ChatGPT van OpenAI](https://chatgpt.com/) en [Google Search](https://www.google.com/). Zoek met je team nog minstens twee andere AI-bronnen.
2. Vergelijk de resultaten met elkaar en maak een short-list van vijf belangrijke SvelteKit principes en best-practices. Deze bespreken we klassikaal.
3. Elk aanwezig teamlid kiest één van de vijf principes en best-practices en maakt een [Gist @ GitHub](https://gist.github.com) waarin je dit principe helder uitlegt met voorbeeldcode.
4. Wissel van tafel, je mag niet bij je eigen team aanschuiven. Presenteer jouw Gist en leer van je klasgenoten!

#### Extra bronnen (ProTips!)
- Lees meer over [pair programming](http://www.extremeprogramming.org/rules/pair.html) op een site met de [eXtreme Programming regels](http://www.extremeprogramming.org/rules.html). Waarschijnlijk herken je veel elementen uit de manier waarop we bij FDND samenwerken.
- [How to Use LLMs as a Coding Assistant (The Prompt Engineer's Way)](https://freedium.cfd/https://medium.com/design-bootcamp/how-to-use-llms-as-a-coding-assistant-the-prompt-engineers-way-f3fa8ea3aa2c)
- Leer meer over het maken van goede prompts via [Prompt Engineering Guide](https://www.promptingguide.ai/)

### ✒️ Leervragen (16:15)

Zet de antwoorden in je learning journal.

1. Welke stappen neem je om een project in SvelteKit op te starten?
2. Hoe kan je AI gebruiken om principes en best-practices van een framework te ontdekken?
3. Welke SvelteKit principes en best-practices heb je geleerd te gebruiken?
-->