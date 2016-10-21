The detail of ArcGIS web map spec is [here](https://developers.arcgis.com/web-map-specification/) :page_facing_up: 

### Operational Layers

- [ ] ArcGISImageServiceVectorLayer
- [x] CSV
- [x] ArcGISFeatureLayer
    - [x] FeatureService
    - [x] FeatureCollection (see [#34](https://github.com/ynunokawa/L.esri.WebMap/issues/34))
        - [x] Point
        - [x] Line
        - [x] Polygon
- [ ] GeoRSS
- [x] ArcGISImageServiceLayer
- [x] KML
- [x] ArcGISMapServiceLayer
- [x] WMS
- [x] WMTS
- [x] WebTiledLayer
- [ ] VectorTileLayer (ref [Esri/esri-leaflet-vector](https://github.com/Esri/esri-leaflet-vector))
    - [ ] Esri Vector Basemaps
    - [ ] Others
- [ ] ArcGISStreamLayer (ref [rowanwins/esri-leaflet-socket](https://github.com/rowanwins/esri-leaflet-socket))
- [ ] ArcGISTiledImageServiceLayer
- [x] ArcGISTiledMapServiceLayer

### Renderer

- [x] Heatmap (There is a subtle differences in rendering between Leaflet.heat and esri/renderers/HeatmapRenderer.)
    - using [Esri Leaflet Heatmap Feature Layer](https://github.com/Esri/esri-leaflet-heatmap-feature-layer) and [Leaflet.heat](https://github.com/Leaflet/Leaflet.heat)
- [ ] Temporal
- [ ] Label
    - [x] Point
    - [x] Line (it should be improved with [Leaflet.TextPath](https://github.com/makinacorpus/Leaflet.TextPath/blob/gh-pages/leaflet.textpath.js))
    - [x] Polygon
    - [ ] Dynamically reposition
    - [ ] Styling

##### The below features depend on [Esri Leaflet Renderers](https://github.com/Esri/esri-leaflet-renderers#limitations) (see [#34](https://github.com/ynunokawa/L.esri.WebMap/issues/34))

- [x] MarkerSymbol
    - [x] Circle
    - [x] Cross
    - [x] Diamond
    - [x] Square
    - [x] X
    - [x] Picture (Base64)
- [x] LineSymbol
    - [x] Solid
    - [x] Dash
- [ ] FillSymbol
    - [x] Solid
    - [ ] Picture
- [ ] TextSymbol
- [ ] Rotation
- [x] Simple
- [x] ClassBreaks
- [x] UniqueValue
- [ ] VisualVariables
    - [x] Size
    - [x] Color
    - [ ] Opacity
- [ ] Predominance
- [x] LayerOpacity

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
- [ ] Token
    - [x] Map
    - [ ] Layers
- [ ] Non-Mercator Projections

### UI Components

They may be created as React Components in [react-webmap](https://github.com/ynunokawa/react-webmap) repo.

- [ ] Table
- [ ] Legend (ref [w8r/esri-leaflet-legend](https://github.com/w8r/esri-leaflet-legend))
- [ ] Time Slider