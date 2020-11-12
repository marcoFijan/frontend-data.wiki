Nadat ik de data had verzameld kon ik aan de slag met de benodigde data verzamelen om mijn concept te kunnen visualiseren.

## Filter
Ik begon met het ophalen van alleen de data die ik kon gebruiken. Hiervoor maakte ik een functie genaamd filterUnknown.
Hier gaf ik een array terug die alleen maar ingevulde waardes hadden.
```javascript
const filterUnknown = function(parkingGarages){
   return parkingGarages.filter(garage => garage.location && garage.capacity)
}
```

Later besloot ik om alleen op location te controleren. Capacity null is namelijk ook te gebruiken bij berekeningen. 
```javascript
const filterUnknown = function(parkingGarages){
   return parkingGarages.filter(garage => garage.location)
}
```