### Legend for layer types

| Layer type | Value (in WebMap JSON) | Value (in L.esri.WebMap) | Class |
|:---------------|:----------------:|:----------------:|:----------------:|
| Basemap Layer | `'ArcGISTiledMapServiceLayer'` | `'TML'` | `L.esri.TiledMapLayer` |
|  | `'OpenStreetMap'`<br>or<br>`'WebTiledLayer'` | `'TL'` | `L.TileLayer` |
| Feature Collection | `'ArcGISFeatureLayer'` | `'FC'` | [`L.LayerGroup([FeatureCollection, L.FeatureGroup])`](https://github.com/ynunokawa/L.esri.WebMap/blob/master/src/FeatureCollection/FeatureCollection.js) |
| ArcGIS Feature Layer | `'ArcGISFeatureLayer'` | `'FL'` | `L.LayerGroup([L.esri.FeatureLayer, L.FeatureGroup])` |
| CSV Layer | `'CSV'` | `'CSV'` | [`CSVLayer`](https://github.com/ynunokawa/L.esri.WebMap/blob/master/src/FeatureCollection/CSVLayer.js) |
| KML Layer | `'KML'` | `'KML'` | [`KMLLayer`](https://github.com/ynunokawa/L.esri.WebMap/blob/master/src/FeatureCollection/KMLLayer.js) |
| ArcGIS Image Service Layer | `'ArcGISImageServiceLayer'` | `'IML'` | `L.esri.ImageMapLayer` |
| ArcGIS Map Service Layer | `'ArcGISMapServiceLayer'` | `'DML'` | `L.esri.DynamicMapLayer` |
| ArcGIS Tiled Map Service Layer | `'ArcGISTiledMapServiceLayer'` | `'TML'` | `L.esri.TiledMapLayer` |
| Heatmap Layer | `'ArcGISFeatureLayer'` | `'HL'` | `L.esri.Heat.heatmapFeatureLayer` |
| Web Tiled Layer | `'WebTiledLayer'` | `'TL'` | `L.TileLayer` |
| WMTS | `'WebTiledLayer'` | `'TL'` | `L.TileLayer` |
| WMS | `'WMS'` | `'WMS'` | `L.TileLayer.wms` |