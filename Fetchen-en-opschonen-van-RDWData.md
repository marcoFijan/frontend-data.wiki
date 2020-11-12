## Onderzoek van de data
Voor mijn concept had ik 3 hoofd elementen nodig. Ik moest per parkeergarage weten wat de **capaciteit** was, of deze parkeergarage **toegankelijk** was en **waar** deze parkeergarage was. 

Voor de capaciteit en toegankelijkheid kon ik makkelijk de [RDW Dataset: Specificaties Parkeergebied](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-SPECIFICATIES-PARKEERGEBIED/b3us-f26s/data) gebruiken. Hier zat _capacity_ en _disabledAccess_. Alleen het koppelen met een locatie was een probleem. 

In elke dataset zat een algemene 'identifier'-kolom. Deze heette _areaManagerId_ en _areaId_. Met deze kolommen kon je andere datasets met elkaar linken. Het probleem was alleen dat niet elke dataset dezelfde areaManagerId en areaId. Wanneer ik deze dataset dus zou linken met een andere dataset die ook areaManagerId en areaId had én ook de locatie had, zou ik niet alles kunnen linken en zou er data ongebruikt blijven. Hierdoor hield ik uiteindelijk weinig data over die ik kon gebruiken. 

Er was gelukkig nog een andere manier. Er was ook een API beschikbaar die alle parkeergarages had. Al die parkeergarages hadden dan weer een link, _staticDataUrl_, met daarin alle specifieke data over die parkeergarage. Dat zag er zo uit:
```javascript
{
  "ParkingFacilities": [
    {
      "name": "P+R Station Appingedam (Appingedam)",
      "identifier": "fc749565-1fe9-42f0-920a-3b4e718d62f9",
      "staticDataUrl": "https://npropendata.rdw.nl//parkingdata/v2/static/fc749565-1fe9-42f0-920a-3b4e718d62f9",
      "limitedAccess": false,
      "staticDataLastUpdated": 1601717435
    }
  ]
}

```

[![afbeelding.png](https://i.postimg.cc/VN5nGNKn/afbeelding.png)](https://postimg.cc/WDLdtsL1)

Wanneer je naar die staticDataUrl ging, kreeg je iets wat leek op dit:

[![afbeelding.png](https://i.postimg.cc/VN5nGNKn/afbeelding.png)](https://postimg.cc/WDLdtsL1)

Hier zat alle data die ik nodig had voor mijn concept. Om deze hele lap data makkelijk te kunnen gebruiken, wilde ik dit omzetten naar iets zoals dit:

[![afbeelding.png](https://i.postimg.cc/1zZctSBq/afbeelding.png)](https://postimg.cc/dh4THzzs)

## Ophalen van de data
Ik had me eerst gefocust om alle data op te halen en deze op te slaan in een json. Dit ging vrij makkelijk. Ik gebruikte [de code van Laurens Aardloudse](https://vizhub.com/Razpudding/c2a9c9b4fde84816931c404951c79873?edit=files&file=index.js) als bron om alle data uit de staticDataUrl's op te halen en die op te slaan in een nieuwe array. 
Hier hoefde ik me nog geen zorgen te maken over opschonen van de data want het enige wat ik deed was alles simpelweg opvragen en opslaan.
Eerst haalde ik alleen de url's op in een algemene function
```javascript
async function setupData(){
  const parkingOverview = await getData(overviewRDWUrl)
  const combinedData = await combineData(parkingOverview)
  download_txt(combinedData)
}
```

Dat doe ik eerst met een simpele getData function
```javascript
async function getData(url){
  const parkingOverview = await d3.json(url)
  setTimeout('', 2000) // Dummy timeout for rateLimit
  return parkingOverview
}
```

Vervolgens, nadat ik de data heb verzameld voer ik de combineData uit. Hier zit eigenlijk het lastige stukje waar ik de staticDataUrl's ophaal en deze bewaar in een array.
```javascript
async function combineData(parkingOverview){
  const parkingOverviewSliced = parkingOverview.ParkingFacilities
  const parkingIdentifiers = parkingOverviewSliced.map(garage => garage.identifier)
  console.log(parkingIdentifiers)
  // const baseUrl = proxyUrl + overviewRDWUrl + 'static/'
  const baseUrl = overviewRDWUrl + 'static/'

  parkingFacilityArray = parkingIdentifiers.map(identifier => getData(baseUrl+identifier))
  console.log(parkingFacilityArray)
  const dataCollection = await Promise.all(parkingFacilityArray)
  const dataCollectionArray = dataCollection.map(garage => garage.parkingFacilityInformation)
  return dataCollectionArray
}
```

############################## MORE INFORMATION ABOUT SAVING ONLY NEEDED DATA INCOMMING!!! ##########################################