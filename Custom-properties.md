# toelichting custom properties 

Ik heb een aantal custom properties toegepast op de hallen styleguide en op mijn we love webpage. 

## Werkwijze

Ik heb nog niet eerder gewerkt met custom properties, maar wel heb ik gezien hoe andere klasgenoten het gebruiken. Zo zag ik dat er op de styleguide al best veel werd gewerkt met custom properties. Daarom had ik besloten om een klein deel van de website te pakken waar het nog niet werd gedaan en heb ik het ietsjes uitgebreiden toegepast op mijn we-love-webpage. 

Hieronder staan een aantal voorbeelden. In de eerste voorbeeld zie je een before, dus voordat de customproperties werden toegepast. Daaronder zie je hoe het eruit ziet nadat ik heb geprobeerd zo veel mogelijk aan te passen. 

### CustomPropDeel1

```
.button-primary {
  width: 10.7em;
  margin: 0.75em 2em;
  padding: 1em;
  padding-top: 0.9em;
  font-size: 1em;
  text-align: center;
  border-radius: 2.5em;
  border-style: none;
  color: #272932;
  background-color: #46aa64;
  cursor: pointer;
  transition: all 0.3s ease-in-out;
}

```



```
:root {
  --background-button: #46aa64;
  --main-font:Arial, Helvetica, sans-serif;
  --main-text-color:#fff;
  --primary-text-color: #272932;
}
```
 


```
.button-primary {
  list-style: none;
  font-weight: 600;
  width: 10.7em;
  padding: 1em;
  padding-top: 0.9em;
  font-size: 1em;
  text-align: center;
  border-radius: 2.5em;
  border-style: none;

  font-family: var(--main-font);
  color: var(--primary-text-color);
  background: var(--background-button);

  cursor: pointer;
  transition: all 0.3s ease-in-out;
}

```

### CustomPropDeel2

Ik heb ook nog een aantal customproperties toegepast op mijn we love web notes website, hierbij een klein deel ervan:

```

:root {
  --background-color: #9d9d9b;
  --mainColor: #006b38ff;
  --secundaryColor: #101820ff;
  --headerbackgroundColor: rgb(29, 29, 29);
}

body {
  background: var(--background-color);
}

header {
  
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 1em;
  width: 100%;
  font-size: 1.5em;

  color: var(--mainColor);
  border-bottom: var(--mainColor) 3px solid;
  width: 100%;
  background-color:var(--headerbackgroundColor);
}







