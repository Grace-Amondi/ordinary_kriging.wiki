## Resources Used 

### Mapbox GL

[Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/api/ "Mapbox GL JS") is a JavaScript library used to render interactive maps. This application uses Mapbox GL to create a map object,
display geojson data, create layers from the datasets and create layer groups from the layers.

### Turf JS

[Turf JS](https://turfjs.org/ "Turf JS") provides a set of submodules for advanced geospatial analysis on the browser. This application
uses turf js to create point features, append attribute data to point data and create feature collections from the point data

### Mapbox GL plugins

#### mapbox-gl-controls 
 
[mapbox-gl-controls](https://github.com/bravecow/mapbox-gl-controls "mapbox-gl-controls github") provides an array of controls that
can be added to the map to enhance interactivity. This application uses mapbox-gl-controls's RulerControl,CompassControl,ZoomControl and AroundControl
submodules.

### Javascript FileReader
[Javascript FileReader](https://developer.mozilla.org/en-US/docs/Web/API/FileReader "Javascript FileReader") enables asynchronous reading of contents of
files (or raw data buffers) stored on the user's computer, using File or Blob objects to specify the file or data to read.This was used
in reading of training and test geojson data.

### FileSaver

[FileSaver](https://github.com/eligrey/FileSaver.js/ "filesaver") enables saving files on the client-side which is exactly what it was used for in this application. With the saveAs() 
function you are good to go.

### Parcel
[Parcel](https://parceljs.org/getting_started.html "Parcel") is a web application bundler. It has been used to bundle this application
into a minified version.Parcel also converts JS assets to ES5.

### Materialize
[Materialize](https://materializecss.com/ "Materialize") has been used to design the app's beautiful user interface with mobile responsiveness,
grids and cards. 

### Geojson-Generator
[Geojson-Generator](https://geojson-generator.surge.sh/ "Geojson-Generator") is a tool that enables generation of random geojson point data within a specified bounding box. This application used it to generate random numeric point data for testing