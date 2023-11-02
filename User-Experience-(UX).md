## Doelgroep SPATwater
De doelgroep zijn voornamelijk mensen die klimaatbewust leven en willen bijdragen aan een leefbare wereld voor de nieuwe generatie en de natuur en klanten die een advies willen krijgen over klimaatadaptatie of het verbeteren van de waterkwaliteit. Leeftijd verschilt tussen jong en oud.

## Lighthouse test resultaten
Uit deze test kwam een hele matige score. Ik heb tijdens deze test nog geen data opgehaald uit Hygraph dus dit is puur met Vue.js.

![image](https://github.com/Amberhva/choices-choices-justify-your-tech-stack/assets/112861033/092cdbb1-2b46-4927-9118-1ab37fe270a9)

## Performance
![image](https://github.com/Amberhva/choices-choices-justify-your-tech-stack/assets/112861033/d9d54f31-3f2e-44bc-b59f-f64dc3ecb4f7)

![image](https://github.com/Amberhva/choices-choices-justify-your-tech-stack/assets/112861033/7d0dafe9-4d95-4a00-a290-0cae8f2f38a4)

Uit de test is gebleken dat er een aantal dingen zijn waar de performance nog op kan verbeteren. Dit zijn:
* Properly size image - geef afbeeldingen de juiste groottes
* Serve images in next-gen formats - svg's, WebP of andere afbeelding formats gebruiken zodat er minder data consumptie is in plaats van JPEG of PNG.
* Avoid enormous network payloads - Probeer je totale byte size onder de 1600 KiB te houden.
* Ensure text remains visible during webfont load - De makkelijkste manier om dit op te lossen is door dit te doen:
```css
@font-face {
  font-family: 'Pacifico';
  font-style: normal;
  font-weight: 400;
  src: local('Pacifico Regular'), local('Pacifico-Regular'),
    url(https://fonts.gstatic.com/s/pacifico/v12/FwZY7-Qmy14u9lezJ-6H6MmBp0u-.woff2)
      format('woff2');
  font-display: swap;
}
```
* Page prevented back/forward cache restoration - Ik weet niet wat dit precies inhoudt na het inlezen van deze bron, maar het heeft te maken met de navigatie: [Bron](https://developer.chrome.com/docs/lighthouse/performance/bf-cache/?utm_source=lighthouse&utm_medium=devtools)

## Toegankelijkheid
![image](https://github.com/Amberhva/choices-choices-justify-your-tech-stack/assets/112861033/3251aeec-46b4-49ec-a36d-2c3f5e13f61e)

![image](https://github.com/Amberhva/choices-choices-justify-your-tech-stack/assets/112861033/b6a14e6c-0cd8-40e1-b8dd-5055c360382c)

De toegankelijkheid mag ook verbeterd worden. Het zijn gelukkig wel kleine dingen wat snel en makkelijk op te lossen is.

## JavaScript disabled
Ik wist dat Vue.js een puur JavaScript-framework is en dat dit een groot probleem gaat zijn voor de oudere doelgroep die misschien oudere devices hebben. Zij zouden de website niet kunnen bezoeken. De jongere doelgroep dan weer wel vanwege de snellere devices.

![image](https://github.com/Amberhva/choices-choices-justify-your-tech-stack/assets/112861033/b79eaa3d-486b-4b29-b6a0-4ba4a656dfe8)


