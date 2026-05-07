# Adresni registar (Address registry)

For the project use the [DINA tool](https://dina.osm-hr.org/ar/report.html).

## Setup

To aid in the project [JOSM](https://wiki.openstreetmap.org/wiki/JOSM) is required and having JOSM remote control active.

![JOSM remote control](./josm-remote.png)

To activate the control go to `Edit > Preferences > Remote Control`. Make sure that `Enable remote control` is checked.

## Recommended procedure

1. Choose `100% preklopljene adrese` button. Choose each link subset and upload the changes. Make sure the changeset conventions are followed. This first steps prefills the existing addresses with the DGU data, especially `ref:HR:kucni_broj=*`, which is an unique reference id value for DGU.
2. Some locations have no street name signs. For these instances the convention is to replace the `addr:street` key with `addr:place` key. Best is to use an Overpass query `building=* AND "addr:street"=*`, then use the query with the "Search for objects" tool with the respective street/place names. Optionally append to the changeset comment `update addr:street to addr:place to follow convention`.

## Changeset conventions

The changeset should have this form with

`comment = DGU address import (updating street and housenumber after cadastre refresh), https://c.osm.org/t/137215'`

`source = DGU`
