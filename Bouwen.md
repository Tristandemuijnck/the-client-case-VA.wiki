# Github
Voorafgaand aan het bouwen heb ik ervoor gezorgd dat er een duidelijke structuur aanwezig is op Github. Zo heb ik aparte mapjes aangemaakt voor de styling, scripts en andere resources zoals images.

<img src="https://user-images.githubusercontent.com/43402897/195670664-dc840ed2-8d98-4092-a8d7-7070a125171c.png" width="300">

***

# Structuur & Landing page 
Ik ben begonnen met het maken van de juiste files. Denk hierbij aan index.html, styles.css en script.js. Daarna heb ik een begin gemaakt aan de landing page (index), zodat ik een goede basis heb om mee verder te werken. Hier heb ik wat basis styling aan toegevoegd om een idee te krijgen hoe de website ongeveer verdeeld gaat worden. 

![image](https://user-images.githubusercontent.com/43402897/195672054-3e9f02c6-b15b-41e2-8ab9-a32f326fe342.png)

Hier ben ik begonnen met een `<header>`, een `<main>` en in de main een `<section>`. Vervolgens heb ik twee headings toegevoegd aan de main. Een voor de titel en een voor de subtitel. In de `<section>` heb ik vier buttons geplaatst, ieder voor een content page. Het is uiteindelijk mijn idee om een 2 bij 2 grid te maken voor de buttons.

# Content page
Met een goede basis op de landing page was het tijd om een basis te maken voor de content pages. Ik heb hier uiteindelijk 1 page voor gemaakt, omdat het enige wat veranderd op de vier verschillende content pages, de content zelf is. 

![image](https://user-images.githubusercontent.com/43402897/195674344-a4ea53ca-f521-4f8d-aaea-2bd8b994b465.png)

Ik heb hier gebruik gemaakt van een `<header>`, `<main>` en `<section>` net als op de landing page. Daarnaast heb ik ook nog een `<nav>` toegevoegd voor navigatie door de verschillende kaarten met info. De `<section>` bestaat hier weer uit een aantal kaarten met elk een `<article>` die elk weer een `<h2>` en een `<p>` bevatten.

***

# Responsiveness & Mobile landing page
De verschillende pages moeten allemaal responsive zijn op verschillende soorten apparaten. Ik heb ervoor gekozen om drie main apparaat groottes te gebruiken, namelijk: Mobile, Tablet en Desktop. 

<img src="https://user-images.githubusercontent.com/43402897/195677683-f945f72a-6a5f-4f51-ab2d-fd85eec4be8b.png" width="300">


Ik ben begonnen met de mobile responsiveness, omdat het naar mijn idee makkelijker is om elementen te vergroten naar een grotere page dan te moeten verkleinen waardoor het mogelijk niet allemaal past. Mocht ik meer elementen toe willen voegen aan de grotere schermen, kan ik gebruik maken van `display: none` om de elementen te hiden bij de mobile versie.

***

# Tablet & Desktop
Na de mobile versie ben ik aan de slag gegaan met de tablet & desktop versie. Wat de landing page betreft is het verschil voornamelijk spacing tussen de buttons.

<img src="https://user-images.githubusercontent.com/43402897/195680676-5cd6fce3-2be9-4c69-9c4f-8614c859d952.png" width="400">
<img src="https://user-images.githubusercontent.com/43402897/195680894-de6e4b80-47b9-49fb-8ea9-8438ff20d84f.png" width="600">

***

# Content Page Responsiveness
Nu was het tijd om de content page responsive te maken. Hier kreeg ik met het probleem te maken dat er vanaf tablet grootte een navigatieblok links in beeld staat naast de kaarten. Hier is in de mobile versie niet genoeg ruimte voor en dus moest ik hier een oplossing voor verzinnen. Dit heb ik uiteindelijk gedaan door het gebruik van een one-column-layout en het gebruik van `white-space: nowrap` en `overflow: auto`. Dit zorgt ervoor dat de verschillende `<nav>` items horizontaal worden afgebeeld en van het scherm verdwijnen. De gebruiker kan nu swipen/scrollen om de rest van de items te zien.

## Mobile
<img src="https://user-images.githubusercontent.com/43402897/195684148-ae352784-55d6-4830-8554-2eb4ff6e0e5c.png" width="300">


## Tablet
<img src="https://user-images.githubusercontent.com/43402897/195684469-285b9f7c-5e6d-47a5-b631-6ece3448cc4f.png" width="500">


## Desktop
<img src="https://user-images.githubusercontent.com/43402897/195684759-79d0d206-0d57-482c-9e54-e1804d927575.png" width="600">

***

# Toolgankelijkheid Versie 1.0
Na al deze toevoegingen was de tool klaar voor een eerste versie release. 
Enkele toevoegingen zijn: 
- Een meer info knop die er voor zorgt dat de uitleg en tips kunnen worden uit- en ingeklapt vanuit een info kaart met een simpele button; 
- Hover effecten bij de landing page buttons, navigatie list naast de kaarten en de meer info knoppen; 
- Content op de andere 3 content pages.
- Alle kaarten openen/sluiten button voor het makkelijk openen en sluiten van kaarten.

## Meer info button & hover effect
<img src="https://user-images.githubusercontent.com/43402897/195688426-3f3241ad-ad91-47c2-837f-f23405714e77.png" width="600">

## Alles openen button
<img src="https://user-images.githubusercontent.com/43402897/195688712-e70700ed-37f7-4da4-82b1-ea8ae593add0.png" width="600">


