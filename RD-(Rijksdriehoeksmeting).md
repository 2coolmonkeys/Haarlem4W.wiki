# Wat is RD?

Coördinaten in het stelsel van de **Rijksdriehoeksmeting** of kortweg Rijksdriehoekscoördinaten (ook wel: RD-coördinaten) zijn de coördinaten in het geodetisch coördinatensysteem dat voor Europees Nederland op nationaal niveau wordt gebruikt als grondslag voor geografische aanduidingen en bestanden, zoals in een geografisch informatiesysteem (GIS) en op kaarten van het kadaster en andere overheden (zoals: Basiskaart Grootschalige Topografie (BGT), kadastrale kaart en topografische kaarten).

[Bron: Wikipedia](https://nl.wikipedia.org/wiki/Rijksdriehoekscoördinaten)

# Wat gebruiken apps?

Het **World Geodetic System 1984 (WGS 84)** is het coördinatenreferentiesysteem voor de aarde dat, op enkele centimeters na, gelijk is aan het officiële (maar minder toegankelijke) International Terrestrial Reference System ITRS.

WGS 84 is ontworpen voor gps en wordt daarom beheerd door de National Geospatial-Intelligence Agency, een onderdeel van de Amerikaanse defensie. WGS 84 wordt standaard gebruikt door gps-ontvangers (hoewel ook andere systemen kunnen worden ingesteld). Daardoor is WGS 84 een van de meest gebruikte wereldwijde coördinatensystemen.

[Bron: Wikipedia](https://nl.wikipedia.org/wiki/WGS_84)


# Hoe gebruik je RD op bestaande kaarten

Voor veel applicaties zijn er tools beschikbaar die RD kunnen omrekenen naar WGS 84.
Ten eerste ondersteunen geo-data servers vaak meerdere formaten.
Soms is het mogelijk om de data, met een extra argument, direct in het gewenste coördinatensysteem op te vragen.

Voor web applicaties is er Proj4js [http://proj4js.org/](http://proj4js.org/), een code-bibliotheek waarmee het omrekenen gedaan kan worden.
Deze code kan worden ingeladen en gebruikt in de web-kaart toolset OpenLayers.
Een code-voorbeeld:

```javascript
proj4.defs('EPSG:28992',"+proj=sterea +lat_0=52.15616055555555 +lon_0=5.38763888888889 +k=0.9999079 +x_0=155000 +y_0=463000 +ellps=bessel +towgs84=565.417,50.3319,465.552,-0.398957,0.343988,-1.8774,4.0725 +units=m +no_defs");

var projection = new ol.proj.get('EPSG:28992');
```

Voor de bekende web-kaart tool Leaflet zijn plugins beschikbaar die deze code nog makkelijker bruikbaar maken, bijvoorbeeld [Proj4Leaflet](http://kartena.github.io/Proj4Leaflet/). Een code-voorbeeld:

```javascript
var RD = new L.Proj.CRS.TMS(
  'EPSG:28992',
  '+proj=sterea +lat_0=52.15616055555555 +lon_0=5.38763888888889 +k=0.9999079 +x_0=155000 +y_0=463000 +ellps=bessel +units=m +towgs84=565.2369,50.0087,465.658,-0.406857330322398,0.350732676542563,-1.8703473836068,4.0812 +no_defs',
  [-285401.92,22598.08,595401.9199999999,903401.9199999999],
  { resolutions: [3440.640, 1720.320, 860.160, 430.080, 215.040, 107.520, 53.760, 26.880, 13.440, 6.720, 3.360, 1.680, 0.840, 0.420] }
);
```