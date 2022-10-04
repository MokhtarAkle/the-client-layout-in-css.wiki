## Breakdown schets grid:
![basis layouts schets](https://user-images.githubusercontent.com/45001009/193559319-30f4eebc-114a-4eab-ba0a-49b24bf97485.png)
![breakdown layout](https://user-images.githubusercontent.com/45001009/193895212-6b37df77-af8c-4a35-88d0-21c96a364edf.png)

## Uitleg code:

### Algemene uitleg layouts:
Er wordt gebruik gemaakt van `grid-template-areas` om een grid op te stellen in combinatie met `grid-template columns` en `grid-template-rows`. Het aantal en de grootte worden aangepast gebaseerd op de breakdown schetsen. Er wordt voor de laatste 5 layouts gebruik gemaakt van `grid-area` op de children om ze te plaatsen in het grid. Dit is een shorthand property die `grid-row-start` `grid-column-start`, `grid-row-end` en `grid-column-end` combineert om de plaatsing van de elementen te bepalen.

### Advanced layout 2:
Er is gebruik gemaakt van een `rotate `om de 2 elementen die op elkaar geplaatst zijn te weergeven zoals gevraagd.

### Advanced layout 3: 
Er wordt gebruik gemaakt van `z-index` om de elementen over elkaar te weergeven. Er was voor het eerst noodzaak om `grid-area` te gebruiken om het gele oppervlak te stretchen.

### Advanced layout 4:
Er is gebruik gemaakt van `clip-path` om en een `polygon()` masker over het element te weergeven dat de diagonale snee weergeeft zoals gevraagd. Om de elementen in een rechte diagonale lijn te krijgen is er gebruik gemaakt van een extra lege grid row in het midden van de 4 elementen.

### Advanced layout 7:
Er is gebruik gemaakt van `rotate`en `z-index` om de elementen te weergeven zoals gevraagd. Om het zwarte oppervlak in de correcte positie te krijgen is er gebruik gemaakt van `transform-origin`.

### Advanced layout 8:
Er is gebruik gemaakt van `rotate`en `scale`om het blauwe element als het ware uit het scherm te laten verdwijnen. Om het zwarte element als een driehoek te krijgen is er wederom gebruik gemaakt van `clip-path` met een `polygon()` mask.

### Advanced layout 9:
Er is gebruik gemaakt van `border-radius` om de elementen rond te krijgen. Verder is er gebruik gemaakt van `scale`en veel rondspelen met de fracties die de elementen innemen.
