# Beschikbare parkeerdata uit de datasets

Er zijn verschillende RDW datasets beschikbaar over het parkeren. Hieronder ga ik er een paar langs die me interessant leken. Vervolgens heb ik genoteerd welke data deze datasets bevatten en of ze te combineren zijn met andere datasets

## Lezen van datums
De datums worden als een serie cijfers genoteerd:
_29991231235959_

Dit kan worden herschreven als:
_2999-12-31-23:59:59_

Wat neerkomt op: 
31-12-2999 
23:59:59

***

## Open Data Parkeren: [GEBIED REGELING](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIED-REGELING/qtex-qwd8/data)
Hier kunnen over verschillende areaManagerId's en areaId's tijden gevonden wanneer wanneer er een regeling ingaat. 
De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|AreaManagerID|De AreaManagerID van deze regeling|
|AreaID|De AreaID van deze regeling|
|StartDataAreaRegelation|Start datum van de regeling|
|RegulationID|De id van de regeling zelf om de regeling op te zoeken|
|EndDataAreaRegulation|Eind datum van de regeling|

***

## Open Data Parkeren: [TIJDVAK](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TIJDVAK/ixf8-gtwq/data)
Hier staat bijna dezelfde informatie als in de vorige dataset. Hier is de focus op welke regelementen gelden op welke tijden en in welke locaties. Op elk tijdstip is er dus een regelement te vinden. Hier staat vermeld hoe lang iets onder een regelement valt. Zoals bij een overlap van regelementen. Ook wordt hier specifiek benoemd welke dag deze regelementen van toepassing zijn (Zaterdag, Maandag, Dinsdag etc).

De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|AreaManagerID|De AreaManagerID van deze regeling|
|RegulationID|De id van de regeling zelf om de regeling op te zoeken|
|StartDateTimeFrame|Begin van een periode waarop een bepaald tijdvak geldig is|
|DayTimeFrame|Specifieke dagen waar een tijdvak van toepassing is|
|StartTimeTimeFrame|Tijdstip wanneer een tijdvak begint|
|EndTimeTimeFrame|Tijdstip wanneer een tijdvak eindigt|
|ClaimRightPossible|Mogelijkheid om rechten te verwerven [j/n]|
|FareCalculationCode|Verwijzing naar het tarief van dit tijdvak, NULL als er geen tarief geldt|
|MaxDurationRight|Maximale tijd waarvoor in een tijdvak een recht aan verworven kan worden |
|EndDateTimeFrame|Eindtijd waar de specifieke tijdvak geldig is|
|MinParkingInterruption|Minimale tijd in minuten tussen 2 rechten in hetzelfde gebied voor hetzelfde voertuig die geldt in dit tijdframe|

## Open Data Parkeren: [GPS-COÖRDINATEN PARKEERLOCATIE](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GPS-CO-RDINATEN-PARKEERLOCATIE/k3dr-ge3w/data)
Geeft locaties aan van parkeergarages en verkooppunten

De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|LocationReferenceType|Aanduiding of het een in/uitgang is van parkeerplaats (I-O) of een verkooppunt (VKP)|
|LocationReference|Verwijzing naar de daadwerkelijke in/uitgang en verkooppunt|
|StartDateLocation|Start datum wanneer deze parkeerplaats beschikbaar kwam|
|EndDateLocation|Einddatum wanneer deze parkeerplaats niet meer beschikbaar is|
|Longitude|GPS-waarde 1|
|Latitude| GPS-waarde 2|

### Interessante bevinding
* Locatie zou verbonden kunnen worden met LocationReferenceType en LocationReference
* Geeft inzichtelijk de locatie aan van de parkeerplaatsen met google my maps

## Open Data Parkeren: [GEO Parkeer Garages](https://opendata.rdw.nl/Parkeren/GEO-Parkeer-Garages/t5pc-eb34)
Geeft de locaties van parkeergarages met areaManagerId en AreaId

De volgende kolommen zijn beschikbaar:
| Kolom | Beschikbare data |
|----|-------|
|AreaManagerID|De AreaManagerID van deze regeling|
|AreaID|De AreaID van deze regeling|
|Location|Longitude en Latitude gescheiden met komma (,)|
|StartDateArea|datum wanneer garages van toepassing zijn|
|EndDateArea|datum wanneer garages niet meer van toepassing zijn|
|Usageld|Soort parkeerplaats|

### Interessante bevinding
* Geeft inzichtelijk de locatie van de parkeergarages met Google My Maps: Alleen moeten de longitude en latitude nog gescheiden worden
* AreaManagerID en AreaID zijn te linken met andere datasets
[![image.png](https://i.postimg.cc/XNx52NCc/image.png)](https://postimg.cc/3W4WNT9d)

## Open Data Parkeren: [PARKEERADRES](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKEERADRES/ygq4-hh5q/data)
Parkeerplekken per locatie die in tekst zijn genoteerd met onder andere: postcode, straatnaam en huisnummer

| Kolom | Beschikbare data |
|----|-------|
|ParkingAddressReferenceType|Soort: Gebiedsbeheerder of in/uitgang|
|ParkingAddressReference|Verwijzing naar de daadwerkelijke gebiedsbeheerder of in/uitgang|
|ParkingAddressType|Administratief adres, Feitelijk adres of Postadres|
|StreetName|Straatnaam van adres|
|HouseNumber|Huisnummer van adres|
|ZipCode|Postcode|
|Place|Stad of dorp|
|Province|Provincie|
|Country|Land|
|TelephoneNumber|Telefoonnummer van parkeerplaats|

### Interessante bevindingen
* Dataset te linken met GPS-COÖRDINATEN PARKEERLOCATIE
* Aantallen parkeerplaatsen op te zoeken per plaats en/of gebied
* Rotterdam heeft meer geregistreerde parkeerplaatsen dan Amsterdam
[![image.png](https://i.postimg.cc/9F36nVH0/image.png)](https://postimg.cc/Btg7jr6f)

## Open Data Parkeren: [GEBRUIKSDOEL](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBRUIKSDOEL/qidm-7mkf/data)
Dataset met welk doel de gebruiker de betreffende parkeerplaats gebruikt

| Kolom | Beschikbare data |
|----|-------|
|AreaManagerId|De AreaManagerID van dit gebied|
|UsageId|Indicatiecode van gebruikersdoel|
|UsageIdDesc|Beschrijving van gebruikersdoel|
|StartDateUsageId|Startdatum wanneer gebruikersdoel gehanteerd wordt|
|EndDateUsageId|Einddatum wanneer gebruiksdoel niet meer gehanteerd wordt|
|SpecificationIndicator|Indicator die aangeeft of het gebruiksdoel al dan niet verbijzonderd mag worden|
|SuperiorAreaManagerId|Geregistreerde gebruiksdoel van de gebiedsbeheerder|
|SuperiorUsageId|Code van het gebruiksdoel dat bovenliggend is in de hiërarchie|

### Interessante bevindingen
* Veel mensen doen aan carpoolparkeren (staat er 2 keer in 1 keer met en 1 keer zonder spatie)
* Met AreaManagerId kunnen er andere datasets gekoppeld worden om doeleinden en locaties te combineren
[![image.png](https://i.postimg.cc/cHFQ8d7m/image.png)](https://postimg.cc/47hKDkS7)
[![image.png](https://i.postimg.cc/NG70DdZ3/image.png)](https://postimg.cc/23ym87kG)

## Overige interessante bevindingen:
* Open Data Parkeren: [TARIEFBEREKENING](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-TARIEFBEREKENING/nfzq-8g7y/data) is met **AreaManagerId** te combineren met andere datasets om de hoogte van parkeertarieven te berekenen
* Open Data Parkeren: [PARKING TOEGANG](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-PARKING-TOEGANG/edv8-qiyg/data) kan met **AreaManagerId en AreaId** gecombineerd worden om de mogelijke parkeertijden te zien per stad en locatie
* Open Data Parkeren: [GEBIEDSBEHEERDER](https://opendata.rdw.nl/Parkeren/Open-Data-Parkeren-GEBIEDSBEHEERDER/2uc2-nnv3/data) kan met **AreaManagerId** de naam van de gebiedsbeheerder opgezocht worden



