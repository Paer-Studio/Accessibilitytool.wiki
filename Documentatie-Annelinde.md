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
- Lees pagina
- Contrast hoog
- Smart contrast
- Zichtbare links
- Tekst Groter
- Tekstafstand
- Stop animaties
- Afbeeldingen verbergen
- Dyslexie vriendelijk
- Muis
- Knopinfo
- Tekst uitlijnen

## Belangrijk:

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




