### Layer

- [ ] FeatureCollection
    - [x] Point
    - [ ] Line
    - [ ] Polygon
- [x] FeatureLayer
- [x] ArcGISImageServiceLayer
- [x] ArcGISMapServiceLayer
- [x] ArcGISImageServiceLayer
- [x] ArcGISTiledMapServiceLayer
- [x] WebTiledLayer
- [ ] VectorTileLayer
- [ ] Bing
- [x] OpenStreetMap
- [ ] OGC

### Renderer

- [ ] MarkerSymbol
    - [x] Circle (Simple)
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
- [x] Heatmap (There is a subtle differences in rendering between Leaflet.heat and esri/renderers/HeatmapRenderer.)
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
- [ ] Blend
- [ ] Rotation
- [ ] Label
    - [x] Point
    - [ ] Line
    - [x] Polygon
    - [ ] Dynamically reposition
    - [ ] Styling

### Properties

- [x] Title
- [x] AllLayers
- [x] Bookmarks
- [x] PortalItem

### Events

- [x] Load Map
- [x] Load Metadata

### Other

- [x] UnsupportedLayer (You can see it in a console only.)
- [ ] LayerOpacity
- [ ] LayerVisibility
    - [x] ON/OFF
    - [ ] Scale
- [x] DefinitionExpression
- [ ] Time
- [ ] Popup
    - [x] Title
    - [x] Attributes
    - [ ] Media
    - [ ] Attachments
    - [ ] Date (UNIX -> UTC)
- [ ] Token