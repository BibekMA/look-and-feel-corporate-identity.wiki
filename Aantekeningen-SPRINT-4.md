



### Custom properties 

Deze week waren we bezig geweest met custom properties. Voordat ik begon keek ik eerst de powerpoint slider terug, vervolgens keek ik online een beetje hoe alles werkte, (dus met artikelen en YouTube videos). En vervolgens ging ik aan de slag. Ik heb de properties toegepast in de living style guide, en een andere website waar ik thuis mee bezig was.

--------
Sinds kort zijn we volledig opnieuw begonnen met het maken van onze website. Dit is omdat we vanaf nu mobile first willen beginnen want dat leek ons handiger. Ook hebben we heel wat nieuwe dingen geleerd dat we kunnen toepassen, en dus ook de custom properties. We zijn al bezig met het toepassen van de custom properties, maar we doen het voor nu nog vooral op, typografie en kleuren. Zodra we dit echt goed kunnen zouden we eventueel kunnen uitbreiden naar meer custom properties. 

### Atomic Design 

We hadden les gekregen over atomic design, ik was zelf niet aanwezig bij  de les, alleen ik kreeg te horen van Koen dat het wel handig is om even te checken wat het was. Dus heb ik naar de slides in team gekeken en heb ik een artikel gevonden die ik nog ga lezen.
 
:https://www.bluebirdday.nl/blog/atomic-design-wat-is-hoe-werkt-
het#:~:text=Atomic%20design%20is%20een%20methodiek,een%20pagina%20binnen%20een%20website.

Atomic design is een methodiek om de onderdelen van pagina’s onder te verdelen in elementen en groepen zodat je een solide basis hebt om een website mee te ontwerpen en te bouwen. De term Atomic design is bedacht door [Brad Frost](https://bradfrost.com/blog/post/atomic-web-design/). Brad gebruikt het periodieke stelsel als metafoor voor een pagina binnen een website. 



### CSS nesting 

Om te kijken wat CSS nesting is, heb ik gekeken naar de powerpoint en een artikel. (https://blog.logrocket.com/native-css-nesting/)

CSS nesting helpt je netter CSS schrijven. Hier is een voorbeeld:  


Dit is hoe we normaal gesproken CSS schrijven, en daaronder zie je hoe het eruit ziet als je gebruik maakt van CSS nesting

```
.header {
  background-color: blue;
}

.header p {
  font-size: 16px;
}
.header p span:hover{
  color: green
} 

```
```

.header {
  background-color: blue;
  p {
    font-size: 16px;
    span {
      &:hover {
        color: green
      }
    }
  }

```

#### Problemen CSS nesting 

We zijn al bezig met CSS nesting, dit gaat tot nu toe redelijk goed, alleen zijn we wel wat problemen tegengekomen. Aangezien CSS nesting nog best nieuw is werkt het nog niet heel goed op Safari. Zodra we de live page openen op Safari, zie je dat de helft van onze CSS er niet instaat omdat safari de nesting niet begrijpt. Omdat wij hierdoor niet snapte hoe we verder moesten hadden we aan Dorien feedback gevraagd. Ze liet ons weten dat we nog een aantal aanpassingen moesten doen in onze code, want de stukjes code over nesting hadden we goed genoeg voor Google Chrome geschreven, alleen blijkbaar niet goed genoeg voor Safari, hier gaan we dus nog even naar kijken. 


