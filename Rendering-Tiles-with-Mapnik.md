This page will document our research into the OpenStreetMap stack.

# Mapnik
Mapnik is the standard toolkit used for rendering maps. OpenStreetMap.org itself uses Mapnik. The tool has an entry on the [OpenStreetMap wiki](http://wiki.openstreetmap.org/wiki/Mapnik), and it has its own website, [mapnik.org](http://mapnik.org/). 

Mapnik is used via its language bindings. Bindings exist for [python](https://pypi.python.org/pypi/mapnik/), [node](https://www.npmjs.com/package/mapnik), and c++. To render tiles, you have to write a custom program to do the work. Popular osm-related repositories contain helpful scripts that already do this.

## Helper Repositories
There are two osm-related repositories that are helpful to get started. 

First is [openstreetmap-carto](https://github.com/gravitystorm/openstreetmap-carto). This repository contains the CartoCSS styles used to format [OpenStreetMap.org](http://openstreetmap.org). CartoCSS is a recent development, and Mapnik cannot use the CartoCSS files directly. 

The older project, [mapnik-stylesheets](https://github.com/openstreetmap/mapnik-stylesheets) defines styles in Mapnik XML format. 

Provided you have a generated osm.xml file (from following the process defined at either repository), [mapnik-stylesheets](https://github.com/openstreetmap/mapnik-stylesheets) contains helpful scripts to generate tiles.

## Getting Started (CartoCSS only)
To date, we have only followed the CartoCSS approach, which is probably better for future-proofing our application anyway.

You should follow [the instructions at openstreetmap-carto](https://github.com/gravitystorm/openstreetmap-carto/blob/master/INSTALL.md) to generate and download all the prerequisites we need to use Mapnik. If you get stuck, you can also reference the guide at [switch2osm.org](https://switch2osm.org/loading-osm-data/).

Below is a summary of the artifacts you need to move forward. The process to successfully generate or download the artifacts will vary significantly by your OS.

## Needed Artifacts