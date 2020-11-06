## Basics of D3

### Append
Om svg vormen te creeëren gebruik je .append. Er zijn verschillende keywords om vormen te maken:
```javascript
.append("svg") //create (the) svg 
.append("rect") //create retangle
.append("circle") //create circle
.append("g") // group multiple svg's together
```

### Selection
Voordat je elementen kan appenden, moet je selecteren waaraan je de svg aan wilt appanden:
```javascript
.selectAll("rect") // select all rectangles 
```

### Attribute
Om je sellect aan te passen, gebruik je attributes. Hieronder zijn de belangrijkste voorbeelden:
```javascript
.attr('width', 300) // de breedte van de chart in pixels
.attr('height', 200) // de hoogte van de chart in pixels
.attr('y', d => scaleX(d.id)) // Verdeel de bars over de y as
.attr('transform', 'translate(' + margin.left + ',' + margin.top + ')') // om je margin mee te geven
```
### Data Join
De data kan worden gevisualiseerd door datajoining te gebruiken. Hier geef aan welke elementen gevisualiseerd moeten worden en hoe ze eruit moeten zien.
Data join bestaat uit 3 onderdelen:
[![afbeelding.png](https://i.postimg.cc/6q3FB0WF/afbeelding.png)](https://postimg.cc/JDfpqjBQ)
* Enter: Er zijn meer 'dataregels' dan DOM-elementen > zorg ervoor dat er genoeg DOM-elementen zijn voor alle dataregels
* Update:
* Exit: Er zijn meer DOM-elementen dan dat er data is, verwijder de DOM-elementen die te veel aangemaakt zijn
```javascript
svg.selectAll("rect").data(data) //Select all rectangles, and join them with the data
  .enter().append("rect") // make for every datarow a rectangle
    .attr("width", 300) // the width
    .attr("height", 300) // the height
    .attr("x", 20) // the position of x
    .attr("y", 30) // the position of y
```

### Scaling the data
Data kan op verschillende wijze geschaald worden. In totaal zijn er 12 verschillende manieren om te schalen binnen D3. Deze kunnen worden opgesplitst in de volgende categorieën: 
* Cijfer-data
* Categorie-data
* Geo-data

Daarnaast kunnen er aan de schaal ook een domain en een range meegegeven worden. 
* Domain: Het bereik tussen de minimale en maximale waarden van de data > _Data Space_
* Range: Het bereik van de minmale en maximale waarden in de chart > _Screen Space_
In javascript ziet dit er zo uit:
```javascript
const xScale = scaleLinear()
  .domain([0, max(data, d => d.population)])
  .range([0, width])
```

## Tips en Tricks
* Om data te converteren van **strings** naar **integers**, gebruik je de **+**_variable_ notatie:
```javascript
data.forEach(d => {
  d.population = +d.population
})
```
* Maximale waarde ophalen uit data met max()
```javascript
max(_dataArray_, _function-that-returns-wanted-value_)

///////////////////////////////////////
max(data, d => d.population)
```
