## Technical spike - Leaflet vs OpenLayers
###### Author(s) - Steven Alexander
## Introduction

Comparison of frontend mapping frameworks used to create dynamic maps for users to interact with. 

Expected Beta requirements are:

* Ability to display dynamic and static maps showing UK (England/Wales only) road network with high resolution
* Overlay street works data onto map that can be filtered by area/datetime
* Ability to draw Polygons, lines and points to mark areas for street works
* Possible complex controls such as "snap to", to work with Vector street data
* Work with a reasonable set of browsers (Land Registry supports IE 11+ and Webkit)

## [Leaflet](http://leafletjs.com/)

Small and fast mapping library, with a focus on performance and mobile-friendly maps.

Leaflet is used by [City of Gottenburg works project](https://gotmap.trafikkontoret.goteborg.se/API/Version?version=2.2.0).

Browser support:

* Desktop
    * Chrome
    * Firefox
    * Safari 5+
    * Opera 12+
    * IE 7–11 / Edge
* Mobile
    * Safari for iOS 7+
    * Android browser 2.2+, 3.1+, 4+
    * Chrome for mobile
    * Firefox for mobile
    * IE10+ for Win8 devices

#### Advantages

#### Disadvantages

#### PoC

## [OpenLayers](https://openlayers.org/)

Mature mapping library with a very large feature set.

Used by Land Registry LLC service project.

Browser support (all HTML5 and ECMAScript 5+):
* Desktop
    * Chrome
    * Firefox
    * Safari
    * IE 11 / Edge
* Mobile
    * Unknown, issues with older Android

IE 9/10 and Android 4.x requires polyfil to function, no support for IE 7-8. 

#### Advantages

#### Disadvantages

#### PoC

## Conclusion

## Useful links and references

* [MapBox](https://www.mapbox.com) - free TMS service with sign up for auth tokens
* [OS Mastermap highways network](https://www.ordnancesurvey.co.uk/business-and-government/products/os-mastermap-highways-network.html) - OS map data on streets (free sample available)
* [QGIS](https://www.qgis.org/en/site/index.html) - application to browse/view/edit WMS layer data
* [Docker container for PostGIS](https://github.com/kartoza/docker-postgis) - run with `docker run --name "postgis" -p 5432:5432 -d -t kartoza/postgis` and connect via localhost:5432 docker/docker postgres
## Comments

TODO