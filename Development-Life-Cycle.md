# 1. Analyse

Allereerst heb ik de opdracht goed bestudeerd en doorgelezen en alle HTML/CSS bestanden doorgenomen om de structuur te zien. Ik heb ervoor gekozen om alleen aan de basic layouts te werken, omdat ik de grids echt goed onder de knie wil krijgen en daarna kan ik later eventueel aan de slag met de advanced layouts.

# 2. Ontwerpen

Voor alle 8 basic layouts heb ik een schets gemaakt zodat ik een beter beeld heb hoe ik de grids ga indelen voordat ik begin met het coderen. Met de grijze strepen heb ik aangegeven wat een kolom en/of rij is. <BR><BR>
![Design Sketches-17](https://user-images.githubusercontent.com/112856292/199348292-e2e79307-f176-44df-8b8c-d9d40b20cfb4.jpg)

# 3. Bouwen

Ik heb voor alle layouts de ``grid-area`` gebruikt voor de header, nav, main en footer zodat het gerefereerd kan worden door de ``grid-template-areas`` property. Voor de grid verdeling heb ik de header als _header_ genoemd (bijv. ``grid-area: header;``) en de nav als _nav_ etc. ter verduidelijking.

Het aantal kolommen heb ik aangegeven met ``grid-template-columns`` en het aantal rijen met ``grid-template-rows`` en daarbij alleen maar gebruikt gemaakt van fractions ``fr`` om de grootte van de grids te definiëren. Met ``grid-template-areas`` heb ik de grids stuk voor stuk opgesteld. Daarnaast heb ik ook gebruik gemaakt van ``grid-gap`` om ruimte te creëren tussen alle grids.

Op het begin had ik wel moeite met de opdracht omdat ik de les over grids helaas had gemist, maar na wat zelfstudie met behulp van de [Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/) van CSS Tricks en deze [YouTube tutorial](https://www.youtube.com/watch?v=N731aTpo8TI) over de ``fr`` unit is het mij alsnog gelukt. Nadat ik de eerste layout had gemaakt begon ik het snel onder de knie te krijgen. Ik vond het namelijk verwarrend wat precies een kolom of rij was, want dat haalde ik steeds door elkaar. Uiteindelijk vond ik dit wel een hele interessante opdracht om zo een introductie te krijgen over grids.

### Basic Layout 1

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-1.html
<BR>

```css
   body{
        display: grid;
        grid-gap: 20px;
        grid-template-columns: 1fr 3fr;
        grid-template-rows: 1fr 3fr 1fr;
        grid-template-areas: 
         "header header" 
         "nav main"
         "footer footer";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```

<BR>

### Basic Layout 2

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-2.html
<BR>

```CSS
      body{
        display: grid;
        grid-gap: 20px;
        grid-template-rows: 1.5fr 0.8fr 4fr 1fr;
        grid-template-areas: 
         "header" 
         "nav"
         "main"
         "footer";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```
<BR>

### Basic Layout 3

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-3.html
<BR>

```CSS
      body{
        display: grid;
        grid-gap: 20px;
        grid-template-columns: 1fr 1fr;
        grid-template-rows: 5fr 1fr 1fr;
        grid-template-areas: 
         "main main" 
         "footer footer"
         "header nav";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```

<BR>

### Basic Layout 4

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-4.html
<BR>

```CSS
      body{
        display: grid;
        grid-gap: 20px;
        grid-template-columns: 3fr 1fr;
        grid-template-rows: 1fr 1fr;
        grid-template-areas: 
         "main header" 
         "footer nav";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```

<BR>

### Basic Layout 5

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-5.html
<BR>

```css
      body{
        display: grid;
        grid-gap: 20px;
        grid-template-columns: 1fr 1fr;
        grid-template-rows: 1fr 3fr 0.5fr;
        grid-template-areas: 
         "header header" 
         "main nav"
         "main footer";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```

<BR>

### Basic Layout 6

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-6.html
<BR>

```css
      body{
        display: grid;
        grid-gap: 20px;
        grid-template-columns: 1fr 3fr 1fr;
        grid-template-rows: 1fr 4fr;
        grid-template-areas: 
         "header header footer" 
         "nav main footer";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```

<BR>

### Basic Layout 7

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-7.html
<BR>

```css
      body{
        display: grid;
        grid-gap: 20px;
        grid-template-columns: 1fr 3fr;
        grid-template-rows: 1fr 4fr 0.7fr;
        grid-template-areas: 
         "nav header" 
         "nav main"
         "nav footer";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```

<BR>

### Basic Layout 8

Link: https://maikangn.github.io/the-client-layout-in-css/src/basic/basic-layout-8.html
<BR>

```css
      body{
        display: grid;
        grid-gap: 20px;
        grid-template-columns: 1fr 0.9fr 1fr;
        grid-template-rows: 1fr 4fr;
        grid-template-areas: 
         "header header header" 
         "nav main footer";
         padding: 1em;
         margin: 0 auto;
         max-width: 40em;
      }

      header{
        grid-area: header;
      }

      nav {
        grid-area: nav;
      }

      main {
        grid-area: main;
      }

      footer {
        grid-area: footer;
      }
```

# 4. Integreren

Voor elke aanpassing aan mijn code heb ik GitHub Desktop gebruikt door het te committen en pushen. Daarnaast heb ik de layouts ook online gezet met een live-url met behulp van GitHub Pages.

# 5. Testen
Ik heb lokaal getest op de browser of ik mijn layout goed heb gemaakt. Ik wist alleen niet of het precies de bedoeling was om de hele grids fullscreen te maken want zo leek het heel gestretched op mijn scherm, dus daarom had ik gebruik gemaakt van ``max-width: 40em;``. Anders kon het ook weggelaten worden. Voor de rest werkt alles zoals verwacht.
