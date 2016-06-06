### Legend for layer types

| Layer type | Value (in WebMap JSON) | Value (in L.esri.WebMap) | Class |
|:---------------|:----------------:|:----------------:|:----------------:|
| Basemap Layer | `'ArcGISTiledMapServiceLayer'`<br>or<br>`'OpenStreetMap'`<br>or<br>`'WebTiledLayer'` |
 `'TML'`<br>or<br>`'TL'` | `L.esri.TiledMapLayer`<br>or<br>`L.tileLayer` |
| ^ | `'ArcGISTiledMapServiceLayer'`<br>or<br>`'OpenStreetMap'`<br>or<br>`'WebTiledLayer'` |
 `'TML'`<br>or<br>`'TL'` | `L.esri.TiledMapLayer`<br>or<br>`L.tileLayer` |
| Feature Collection | `'ArcGISFeatureLayer'` | `'FC'` | `L.FeatureGroup` |
| ArcGIS Feature Layer | `'ArcGISFeatureLayer'` | `'FL'` | `L.esri.FeatureLayer` |
| ArcGIS Image Service Layer | `'ArcGISImageServiceLayer'` | `'IML'` | `L.esri.ImageMapLayer` |
| ArcGIS Map Service Layer | `'ArcGISMapServiceLayer'` | `'DML'` | `L.esri.DynamicMapLayer` |
| ArcGIS Tiled Map Service Layer | `'ArcGISTiledMapServiceLayer'` | `'TML'` | `L.esri.TiledMapLayer` |
| Heatmap Layer | `'ArcGISFeatureLayer'` | `'HL'` | `L.esri.Heat.heatmapFeatureLayer` |