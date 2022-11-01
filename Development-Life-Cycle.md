# 1. Analyse

# 2. Ontwerpen

# 3. Bouwen

### Basic Layout 1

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

### Basic Layout 4

### Basic Layout 5

### Basic Layout 6

### Basic Layout 7

### Basic Layout 8

# 4. Integreren

# 5. Testen