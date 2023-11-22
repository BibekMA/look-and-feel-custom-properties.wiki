# toelichting custom properties op de living-style-guide

Ik heb custom properties gebruikt voor de primary button. Ik heb nog niet eerder gewerkt met custom properties dus voor nu heb ik het  vooral op de kleuren en typografie toegepast. In de bovenste code staat de before en daaronder after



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






