### living styleguide 

Met de leertaak zijn we begonnen met het bouwen van de style guide. 

Hier is de link naar de website: https://itsvalyria.github.io/look-and-feel-living-styleguide/

<img width="500" height="500" alt="Scherm­afbeelding 2023-11-22 om 12 22 58" src="https://github.com/BibekMA/look-and-feel-corporate-identity/assets/144009662/43272ede-d552-4bea-aefa-988b771fc94a">

### Custom properties
We hebben ook geleerd om te werken met custom properties, hierin een voorbeeld van hoe ik het heb toegepast.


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


### De hallen website 

Voor de hallen website waren we volledig opnieuw begonnen met omdat, we wilden proberen te werken via mobile first omdat we dit nog niet eerder hadden gedaan. Daarnaast kregen we ook vaker te horen dat het beter/handiger was om mobile first te beginnen. Ook hebben we heel wat nieuwe dingen geleerd dat we kunnen toepassen. 






