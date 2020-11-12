Om je data dynamish te laten updaten, gebruik je de update pattern. 

## Enter
Enter gebruik je altijd wanneer je bars wilt gaan visualiseren. Enter gebruik je om nieuwe elementen weer te geven. 
Enter wordt op de volgende manier gebruikt:
```javascript 
.selectAll('rect').data(d => d)
  .enter().append('rect')
    .attr('x', d => scaleX(d.data.province))
    .attr('y', d => scaleY(d[1]))
    .attr('width', scaleX.bandwidth())
    .attr('height', d => scaleY(d[0]) - scaleY(d[1]))
```
Simpelweg gezegd zorgt enter() ervoor dat er 'genoeg' elementen gemaakt worden voor de data. Bij .selectAll('rect') selecteer je alle 'rectangles', ofwel vierkanten, vervolgens maak je een data join om de data in te laden. Enter gaat dan kijken hoeveel data-elementen er zijn en maakt dan voor al die data-elementen automatisch een DOM-element. In dit geval, een vierkant.

## Exit
Met exit kun je al wat meer dynamische data weergeven. Exit gebruik je zo:
```javascript
svg.selectAll('.layer').data(data)
  .exit()
    .attr('x', '50') // Aanpassing voor DOM-elementen die niet meer bestaan in de data
```

Exit doet eigenlijk precies het omgekeerde van enter. Wanneer je bijvoorbeeld een filter toevoegt die data-elementen verwijderd, moeten de DOM-elementen die deze data laat zien ook verdwijnen. Dat is mogelijk met exit(). Exit kijkt naar je DOM-elementen eerst en vergelijkt dat met de data. Als er te veel DOM-elementen zijn kunnen deze aangepast worden. Door exit().remove() te gebruiken kun je de DOM-elementen verwijderen. Dit ziet er dan zo uit:
```javascript
svg.selectAll('.layer').data(data)
  .exit()
    .remove() // Verwijder DOM-elementen die niet meer bestaan in de data
```

## Update
In tegenstelling tot enter() en exit() is bij update het element zelf de update functie. Wanneer je dus selection uitvoert en vervolgens geen enter() of exit() gebruikt, ben je bezig met een update. 
```javascript
svg.selectAll('.layer').data(data)
  .attr('x', d => scaleX(d.data.province))
  .attr('y', d => scaleY(d[1]))
  .attr('width', scaleX.bandwidth())
  .attr('height', d => scaleY(d[0]) - scaleY(d[1]))
```
Je overschrijft dus eigenlijk de data die je eerder bij een enter() hebt aangegeven. Op die manier 'update' je de DOM-elementen.

## Visualisatie updaten voorbeeld

### Creëer de rectangles
Wanneer je een chart wilt maken begin je eerst met enter()
```javascript
// CREATING FUNCTION

// Create y axis
const yAxisGroup = g.append('g').call(yAxis)

// Create x axis
const xAxisGroup = g.append('g').call(xAxis)

// Select all layers (rectangles)
const layers = svg.selectAll('.layer').data(data)

// Create rectangles
layers.enter()
  .append('rect')
    .attr('class', '.layer')
    .attr('x', d => scaleX(d.data.province))
    .attr('y', d => scaleY(d[1]))
    .attr('width', scaleX.bandwidth())
    .attr('height', d => scaleY(d[0]) - scaleY(d[1]))
```

### Update 
Wanneer de data vervolgens is aangepast, moeten de bars die blijven staan worden geupdate:
```javascript
// UPDATE FUNCTION

// Select all layers (rectangles)
const layers = svg.selectAll('.layer').data(data)

// Update rectangles
layers
  .attr('class', '.layer')
  .attr('x', d => scaleX(d.data.province))
  .attr('y', d => scaleY(d[1]))
  .attr('width', scaleX.bandwidth())
  .attr('height', d => scaleY(d[0]) - scaleY(d[1]))
```
Opnieuw selecteer je alle benodigde DOM-elementen. Maar in plaats van dat er elementen gemaakt moeten worden, hoeven alleen de bestaande elementen geupdate te worden. Er wordt dus geen enter() en geen append() gebruikt.

Maar het kan zijn dat er ook nieuwe data is bijgekomen. Deze DOM-elementen bestaan nog niet. Daarom is het verstandig om ook een enter() te gebruiken in je update functie. 
```javascript
// UPDATE FUNCTION

// Create rectangles for new added data
layers.enter()
  .append('rect')
    .attr('class', '.layer')
    .attr('x', d => scaleX(d.data.province))
    .attr('y', d => scaleY(d[1]))
    .attr('width', scaleX.bandwidth())
    .attr('height', d => scaleY(d[0]) - scaleY(d[1]))
```

Daarnaast is het ook mogelijk dat er data is verdwenen. In dat geval zijn er te veel DOM-elementen. Om dat op te lossen kun je nog een exit().remove() aanroepen om DOM-elementen waarvan er te veel zijn te verwijderen.
```javascript
// UPDATE FUNCTION

// Create rectangles for new added data
layers.exit().remove()
```  

Nu zijn de rectangles volledig geupdate. 

Er is nog 1 ding waar je rekening mee dient te houden. Wanneer data aangepast wordt, is er een grote kans dat 1 van de of beide assen niet meer klopt. Het is daarom ook belangrijk dat je in je update functie opnieuw je assen roept zodat deze opnieuw worden gemaakt:
```javascript
// UPDATE FUNCTION

// Update y axis
yAxisGroup.call(yAxis)

// Update x axis
xAxisGroup.call(xAxis)
```  
