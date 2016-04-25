This is a brief primer on converting the [Winston-Salem GIS data](http://www.cityofws.org/departments/planning/gis/gis-data-sets-for-download) to the appropriate format for use in Finda/Leaflet.

Per the webpage above, the GIS data sets are in "North Carolina State Plane coordinate system, [North American Datum (NAD) 83](http://spatialreference.org/ref/epsg/2264/), units in feet."  'NAD 83' is also known as 'EPSG:2264'.

The world projection system that is used by Finda and has your standard latitude/longitude is [World Geodetic System (WGS) 84](http://spatialreference.org/ref/epsg/4326/), which is also known as 'EPSG:4326'.

:warning: [Issue #4](https://github.com/CodeForWinstonSalem/finda/issues/4) will cause problems if the dataset you choose doesn't use 'point' shape data.

1. Download the dataset that you'd like to convert.  (You don't have to unzip the files.)
2. Open the [Ogre ogr2ogr web client](http://ogre.adc4gis.com/) tool.
3. Using the 'Convert to GeoJSON' window pane:
  * Point the 'File' to the downloaded ZIP file.
  * For 'Source SRS', enter `EPSG:2264`.
  * For 'Target SRS', enter `EPSG:4326`.
  * You can check 'Skip Failures', if you wish, but I didn't.  (I'd rather know of issues.)
4. Click on the `Convert to GeoJSON` button.
5. Output will be almost immediate and will look quite underwhelming.  :smile:
6. From this point, I was able to copy/paste the text into another tool for reformatting and tweaking.

:information_source: Winston-Salem's rough coordinates (latitude/longitude) are approximately `36.0, -80.0`.  Sometimes you'll see the numbers reversed in the data, but leaflet figures it out.  If you don't get the SRS conversions entered properly, you'll see really big numbers like `1611716, 862870`.  Leaflet doesn't understand that.

We could stand to have step 6+ documented better.  A tool would be useful, but we also need to talk data normalization.

This is a good start though.
