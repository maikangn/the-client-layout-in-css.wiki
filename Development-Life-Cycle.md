# 1. Analyse

# 2. Ontwerpen

# 3. Bouwen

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

# 5. Testen