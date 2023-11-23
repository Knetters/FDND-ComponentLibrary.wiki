## Kanzenkaart

Omdat de projectenkaart met Leaflet.js gemaakt is hebben we besloten de kanzenkaart ook op die manier te bouwen. De opzet is simpel omdat Leaflet al aangeroepen wordt vanuit de index pagina:

```javascript
<script>
    import { onMount } from 'svelte';
    import MapMenu from '../molecules/MapMenu.svelte';
  
    onMount(() => {

        // Setting up map
        var map = L.map('map', {
            center: [52.360956, 4.8964073],
            zoom: 10,
            minZoom: 8
        });

        // Leaflet map theme
        // L.tileLayer('https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png',).addTo(map);
        L.tileLayer('https://server.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Base/MapServer/tile/{z}/{y}/{x}',).addTo(map);

        // Loop trough the geojson data

    }); 
</script>
  
<section id="map">
    <MapMenu />
</section>
  
<style>
    section {
        height: 93vh;
        width: 100vw;
        margin-top: 7vh;
        position: absolute;
    }
</style>
```

### Coördinaten

We liepen al snel tegen een probleem aan. De data die we geleverd kregen had een ander soort coördinaten systeem. Leaflet.js gebruikt het latitude en longitude coördinaten systeem (geographic coordinate system) maar de coördinaten in het json bestand gebruikte het zogenoemde projected coordinate systems. Dit werkt niet zonder dat je het omzet.

Ik heb een manier gevonden waarmee je de coördinaten kan omzetten naar latitude en longitude. Namelijk zo:

```javascript
// Define the projected coordinate system
proj4.defs("EPSG:28992", "+proj=sterea +lat_0=52.15616055555555 +lon_0=5.38763888888889 +k=0.9999079 +x_0=155000 +y_0=463000 +ellps=bessel +towgs84=565.417,50.3319,465.552,-0.398957,0.343988,-1.8774,4.0725 +units=m +no_defs");

// Define the projected coordinate system for Leaflet
const crs = new L.Proj.CRS('EPSG:28992', '+proj=sterea +lat_0=52.15616055555555 +lon_0=5.38763888888889 +k=0.9999079 +x_0=155000 +y_0=463000 +ellps=bessel +towgs84=565.417,50.3319,465.552,-0.398957,0.343988,-1.8774,4.0725 +units=m +no_defs', {
    resolutions: [8192, 4096, 2048, 1024, 512], // Adjust the resolutions as per your requirement
    origin: [0, 0],
});

// Create a marker using the projected coordinates
const projectedCoordinates = [141687.4137572499, 452976.41199884575];
const marker = L.marker(projectedCoordinates).addTo(map);
```

Dit is een goeie manier om de coördinaten om te zetten zodat we de Leaflet.js map gewoon kunnen gebruiken. Zo blijf de website consistent en kunnen we verder werken in onderdelen waar we al kennis van hebben. 