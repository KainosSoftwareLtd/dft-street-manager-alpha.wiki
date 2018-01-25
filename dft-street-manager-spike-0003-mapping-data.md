# Mapping data

## WMS/WMTS server comparison

### [GeoServer](http://geoserver.org/display/GEOS/Welcome)

* Used by Land Registry to draw LA boundary lines, deployment and configuration issues

### [MapServer](http://mapserver.org/)

### [Mapnik](http://mapnik.org/)

## Questions

* How do we serve works mapping information so that external tools can access it? 
* Source of mapping information? (OS Mastermap etc.)

The local authority boundaries are available from Ordnance Survey OpenData:
https://www.ordnancesurvey.co.uk/opendatadownload/products.html#BDLINE

The shape file called 'district_borough_unitary_region' will show the correct boundary information.

This shape file is in the projection ESPG:27700 and will need to be converted to the same projection as before being deployed to mapserver. 

The ms4w windows utility can be used to convert maps to different projections. (See: https://ms4w.com/)

The following command with convert the shape file to the required projection:

ogr2ogr -t_srs WGS84 <<path_to_file>>\district_borough_unitary_region_output.shp <<path_to_file>>\district_borough_unitary_region.shp



* WMTS provider (ourselves/provider)
* Do we need to display local authority boundary information?

Overlaying of boundary info examples:
![boundary overlay](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/boundary-overlay.png)

![Boundary zoomed](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/boundary-zoomed.png)



* How do we serve large volumes of works data on maps without crowding?
* How do we filter works data by date?
