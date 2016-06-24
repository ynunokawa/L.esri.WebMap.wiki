The detail of ArcGIS web map spec is [here](https://developers.arcgis.com/web-map-specification/) :page_facing_up: 

### Operational Layers

- [ ] ArcGISImageServiceVectorLayer
- [ ] CSV
- [ ] ArcGISFeatureLayer
    - [x] FeatureService
    - [ ] FeatureCollection (see [#34](https://github.com/ynunokawa/L.esri.WebMap/issues/34))
        - [x] Point
        - [ ] Line
        - [ ] Polygon
- [ ] GeoRSS
- [x] ArcGISImageServiceLayer
- [ ] KML
- [x] ArcGISMapServiceLayer
- [ ] WMS
- [ ] WMTS
- [x] WebTiledLayer
- [ ] VectorTileLayer (ref [Esri/esri-leaflet-vector-basemap-poc](https://github.com/Esri/esri-leaflet-vector-basemap-poc))
- [ ] ArcGISStreamLayer (ref [patrickarlt/StreamLayer.js](https://gist.github.com/patrickarlt/7803ac129d8b15d79c72))
- [ ] ArcGISTiledImageServiceLayer
- [x] ArcGISTiledMapServiceLayer

### Renderer

- [ ] Predominance
- [x] Heatmap (There is a subtle differences in rendering between Leaflet.heat and esri/renderers/HeatmapRenderer.)
    - using [Esri Leaflet Heatmap Feature Layer](https://github.com/Esri/esri-leaflet-heatmap-feature-layer) and [Leaflet.heat](https://github.com/Leaflet/Leaflet.heat)
- [ ] Temporal
- [ ] Rotation
- [ ] Label
    - [x] Point
    - [ ] Line
    - [x] Polygon
    - [ ] Dynamically reposition
    - [ ] Styling

##### The below will be replaced with Esri Leaflet Renderers (see [#34](https://github.com/ynunokawa/L.esri.WebMap/issues/34))

- [ ] MarkerSymbol
    - [x] Circle (Simple)
        - using [Leaflet.VectorIcon](https://github.com/muxlab/Leaflet.VectorIcon)
    - [ ] Cross (Simple)
    - [ ] Diamond (Simple)
    - [ ] Path (Simple)
    - [ ] Square (Simple)
    - [ ] X (Simple)
    - [x] Picture
- [ ] LineSymbol
    - [x] Solid (Simple)
    - [ ] Dash (Simple)
- [x] FillSymbol
- [x] ClassBreaks
- [x] UniqueValue
- [ ] VisualVariables
    - [x] Size (Point)
    - [x] Size (Line)
    - [ ] Size (Polygon)
    - [x] Color
    - [x] UniqueValue + Size
    - [x] ClassBreaks + Size
    - [x] Size + Color
- [ ] LayerOpacity

### Properties

- [x] Title
- [x] AllLayers (Basemap is index '0' of the array)
- [x] Bookmarks
- [x] PortalItem

### Events

- [x] Load Map
- [x] Load Metadata

### Other

- [x] UnsupportedLayer (You can see it in a console only.)
- [ ] LayerVisibility
    - [x] ON/OFF
    - [ ] Scale
- [x] DefinitionExpression
- [ ] Time
- [ ] Popup
    - [x] Title
    - [x] Field
    - [x] Field Visibility
    - [ ] Media
    - [ ] Attachments
    - [ ] Date (UNIX -> UTC)
- [ ] Table
- [ ] Time Slider
- [ ] Token