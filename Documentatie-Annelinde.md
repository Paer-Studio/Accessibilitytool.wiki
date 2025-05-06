# Documentatie Annelinde

## Toegankelijkheid Menu:

Opties:
- Verschillende talen kunnen instellen
  - Nederlands
  - Engels
  - ""

Toegankelijkheidsprofielen:
  - Blind (dan wordt de website voorgelezen)
  - Kleurenblind (dan worden de kleuren aangepast)
  - Slecht zicht (dan wordt de tekst groter)

Overige opties:
- Contrast hoog
- Contrast laag
- Zichtbare links
- Stop animaties
- Afbeeldingen verbergen
- Dyslexie vriendelijk
- Muis vergroten
- Knopinfo
- Tekst uitlijnen

## Onderzoeksfase:

- Uit gesprekken met developers kwam naar voren:
  - Het controleren of de gebruiker al een andere toegankelijkheidstool in de browser gebruikt.
  - Het tonen van een pop-up om hulp aan te bieden binnen de applicatie zelf.

- Twee belangrijke technische randvoorwaarden zijn geïdentificeerd:
  - Het moet grotendeels zonder JavaScript kunnen functioneren, dus we moeten een systeem bedenken waarin dat mogelijk is.
  - Een manier ontwikkelen waarop de tool zichzelf vanuit een private NPM-package kan downloaden en automatisch verbinding maakt met de HTML-elementen van elke webapplicatie.

### Belangrijk:

Ik denk dat het menu een `<form>` of `<div>`-element kan zijn, met drie soorten invoervelden voor de toegankelijkheidsopties:
- select-elementen,
- range inputs,
- checkboxen of radio-buttons.

- Semantische HTML gebruiken
   - Gebruik geen `<div>`s waar het eigenlijk een `<button>`, `<nav>`, `<ul>`, `<section>`, etc. hoort te zijn.
- Toetsenbordtoegankelijkheid
   - Alle functionaliteit moet bereikbaar zijn via het toetsenbord.
- ARIA-attributen juist gebruiken:
- Statebeheer voor toegankelijkheidsprofielen
   - Gebruik een Svelte store zodat je op andere plekken in de app weet welk profiel actief is.
- Globale effecten toepassen (bv. groter lettertype)
   - Gebruik `$profile` in de `+layout.svelte` of `app.css` om bijvoorbeeld `html-` of `body-class` aan te passen.
- Screen reader ondersteuning
- Testen met hulpmiddelen
   - [VoiceOver (Mac)] of [NVDA (Windows)]
   - ChromeVox (Chrome-extensie)
   - Tab-navigatie en Axe DevTools (accessibility checker)

## Bronnen:

- [Voltaren Gel website voor voorbeeld Tool](https://www.voltaren.nl/onze-producten/voltaren-gel/)
- https://www.w3.org/WAI/tutorials/menus/
- https://svelte.dev/docs/svelte/compiler-warnings
- https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles
- https://www.deque.com/axe/devtools/