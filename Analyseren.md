
### Living style-guide

Vandaag (week 1) hebben we gewerkt aan de deeltaak living style-guide. We hebben een user-interface inventory gemaakt, hierin staan all onze huistypen van hele de hallen groep bij elkaar. Hiermee kunnen we naar elkaars werk gaan kijken en inspiratie opdoen. Uiteindelijk gaan we beslissen welke huisstijl we definitief willen toepassen
 
<img width="500" height="350" alt="Scherm­afbeelding 2023-11-13 om 10 50 39" src="https://github.com/BibekMA/look-and-feel-corporate-identity/assets/144009662/5d71a910-eb18-4d3a-be31-52375af2d69f">

Voordat we beginnen met de living stylguide website maken we eerst een Miro Board aan. Hierin komt gemaakt werk te staan van: Eva, Koen, Zainab, Ryan en Bibek. Dit doen we om te kijken wat we allemaal hebben gemaakt en welk huisstijl we definitief willen aanhouden. Vervolgens hebben we via de issues een taakverdeling gemaakt, we hadden een aantal issues gemaakt en verdeelde ze zo op dat iedereen twee taken had. Nu we dit hebben gedaan kunnen we beginnen met het bouwen aan de site. 




### Custom properties 

Deze week waren we bezig geweest met custom properties. Voordat ik begon keek ik eerst de powerpoint slider terug, vervolgens keek ik online een beetje hoe alles werkte, (dus met artikelen en YouTube videos). En vervolgens ging ik aan de slag. Ik heb de properties toegepast in de living style guide, en een andere website waar ik thuis mee bezig was.

--------
Sinds kort zijn we volledig opnieuw begonnen met het maken van onze website. Dit is omdat we vanaf nu mobile first willen beginnen want dat leek ons handiger. Ook hebben we heel wat nieuwe dingen geleerd dat we kunnen toepassen, en dus ook de custom properties. We zijn al bezig met het toepassen van de custom properties, maar we doen het voor nu nog vooral op, typografie en kleuren. Zodra we dit echt goed kunnen zouden we eventueel kunnen uitbreiden naar meer custom properties. 

### Atomic Design 

We hadden les gekregen over atomic design, ik was zelf niet aanwezig bij  de les, alleen ik kreeg te horen van Koen dat het wel handig is om even te checken wat het was. Dus heb ik naar de slides in team gekeken en een artikel gelezen. 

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





### De hallen website

#### user story

Voor de Hallen website hadden we als user story: overzicht van alle initiatieven + direct zicht op vraag/aanbod (moet meteen duidelijk in beeld zijn als je in de website komt). 

Wat hebben we hiervoor gedaan?

We zijn ten eerste volledig opnieuw begonnen met de website, dit hadden we gedaan omdat we mobile first wilden beginnen. We kregen eerder dit schooljaar en nog steeds, te horen dat het handiger is om mobile first te beginnen, en dat hadden we dan ook gedaan. We hebben ten eerste schetsen gemaakt en daarna zijn we aan de slag gegaan. We passen de user story toe, door twee buttons te maken met vraag en aanbod, als je bijvoorbeeld op vraag klikt zie je all het content dat we hebben gemaakt voor vraag, en andersom ook. 

Hier zie je hoe we het uiteindelijk hebben gemaakt: voor nu staat er nog geen content in, we hebben hier nog niet de tijd voor gehad + er moet ook javascript bij, dus we willen graag onze tijd nemen bij het maken ervan 👍 

<img width="800" height="500" alt="Scherm­afbeelding 2023-11-29 om 10 34 46" src="https://github.com/BibekMA/look-and-feel-corporate-identity/assets/144009662/d852aaa1-e8a8-4c06-a51f-e0646e4cb4a3">

#### Schetsen de hallen website 
