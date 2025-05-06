# Tool-logica

De tool moet kunnen werken:
- zonder JavaScript (PE),
- responsief zijn,
- het DOM direct aanpassen,
- instellingen opslaan in geheugen (cookie, cache of local storage),
- en als JavaScript wordt gebruikt, moet dit via SSR gebeuren.

Daarna beginnen we met de UI-ontwikkeling.  
Ik denk dat [popovers](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/popover) goed werken als togglesysteem, omdat ze inmiddels breed ondersteund worden in browsers. Als dat niet zo is, vallen ze terug op een modaal element.  
Het popover-element regelt zelf het verschijnen en verdwijnen van het doelelement (de tool zelf).

Ik denk dat het menu een `<form>` of `<div>`-element kan zijn, met drie soorten invoervelden voor de toegankelijkheidsopties:
- select-elementen,
- range inputs,
- checkboxen of radio-buttons.

Als geen van deze geschikt is, maken we invoerknoppen die verbonden zijn aan functies.

Elke toegankelijkheidsoptie (elke input of knop) moet een eigen component zijn, met een apart JavaScript-bestand (`component.svelte.js` of `component.svelte.ts`) en een serverbestand.

> Ik moet hier nog over nadenken, maar de logica van deze componenten kan op de server draaien om de belasting van de browser te verlagen en het makkelijker te maken om updates door te voeren. Als er een fout optreedt aan de serverkant, moet het standaard terugvallen op client-side rendering.

De toegankelijkheidsoptie moet direct wijzigingen aanbrengen in het DOM. Als dit niet is toegestaan, moet de optie uitgeschakeld worden.  
Deze logica moet verborgen zijn (ik weet nog niet hoe ik dat moet doen).

Alle componenten worden in het formulier geïmporteerd via een array, op basis van hun categorie, en geplaatst in een lijst die bij die categorie hoort.

---

# Design

Op basis van de tool-logica kan er een ontwerp gemaakt worden (#3).  
Het ontwerp moet voornamelijk zwart-wit zijn voor maximaal contrast, met een vleugje PAER-kleuren om de staten van de toegankelijkheidsopties te benadrukken of als accent in het menu.

Voor de input- en UI-styling stel ik voor om de volgende websites te bekijken voor code en inspiratie:
- https://uiverse.io/checkboxes  
- https://storybook.js.org/showcase/glossary  
- https://www.untitledui.com/components/log-in-pages  
- https://tailwindcss.com/plus/ui-blocks/marketing/elements/flyout-menus

Het kan ook gemaakt worden als een [extensie](https://www.youtube.com/watch?v=dR0veB0his4).
