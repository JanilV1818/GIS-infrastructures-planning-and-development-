# GIS-infrastructures-planning-and-development-
Develop a comprehensive GIS solution for effective infrastructure management  and urban planning. Such as Infrastructure Inventory, Transportation Planning, Utilities  Management. Using Geopandas, Rasterio, Shapely, Pyproj, Fiona, Matplotlib, PostGIS, etc. ArcGIS  API for JS, ArcGIS Pro, ArcGIS Online, ArcGIS Experience Builder, ArcGIS Dashboards.

We have used GeoPandas – Vector Data Analysis
import geopandas as gpd

# Load a shapefile (e.g., roads.shp)
gdf = gpd.read_file("roads.shp")

# Filter roads by type
highways = gdf[gdf['road_type'] == 'highway']

# Save result
highways.to_file("filtered_highways.shp")

GeoPandas – Handling vector data (e.g., shapefiles, GeoJSON)

import geopandas as gpd

# Load shapefile
gdf = gpd.read_file("data/roads.shp")

# Filter by attribute
highways = gdf[gdf['road_type'] == 'Highway']

# Plot
highways.plot()

We have used Rasterio – Raster Data Handling
import rasterio
from rasterio.plot import show

# Open and show raster
with rasterio.open('satellite_image.tif') as src:
    show(src)
import rasterio
from rasterio.plot import show

with rasterio.open("data/landsat.tif") as src:
    show(src)
Shapely – Geometrical Operations
from shapely.geometry import Point, Polygon

# Define a point and polygon
point = Point(1, 1)
polygon = Polygon([(0, 0), (2, 0), (2, 2), (0, 2)])

print("Inside polygon:", polygon.contains(point))

Shapely – Geometry operations (buffers, intersections, unions)
from shapely.geometry import Point, Polygon

# Create buffer
p = Point(10, 10)
buffer = p.buffer(2.5)
print(buffer.area)

from pyproj import Transformer

transformer = Transformer.from_crs("EPSG:4326", "EPSG:32643", always_xy=True)
x, y = transformer.transform(77.5946, 12.9716)
print("Projected coordinates:", x, y)

import fiona

with fiona.open("data/roads.shp", "r") as shapefile:
    for feature in shapefile:
        print(feature["properties"])
import fiona

with fiona.open('roads.shp', 'r') as src:
    for feature in src:
        print(feature['geometry'])
import matplotlib.pyplot as plt

gdf = gpd.read_file("data/watersheds.shp")
gdf.plot(column='drain_area', cmap='viridis', legend=True)
plt.title("Drainage Area by Watershed")
plt.show()

import matplotlib.pyplot as plt

gdf = gpd.read_file("roads.shp")
gdf.plot(column='road_type', legend=True)
plt.title("Road Classification")
plt.show()

-- Find all buildings within 100 meters of roads
SELECT b.*
FROM buildings b, roads r
WHERE ST_DWithin(b.geom, r.geom, 100);

-- Find all buildings within 100m of roads
SELECT b.*
FROM buildings b, roads r
WHERE ST_DWithin(b.geom, r.geom, 100);

<script>
require(["esri/Map", "esri/views/MapView"], function(Map, MapView) {
  const map = new Map({ basemap: "topo-vector" });
  const view = new MapView({
    container: "viewDiv",
    map: map,
    center: [77.2, 28.6],
    zoom: 10
  });
});
</script>

require(["esri/Map", "esri/views/MapView"], function(Map, MapView) {
  var map = new Map({ basemap: "topo-vector" });
  var view = new MapView({
    container: "viewDiv",
    map: map,
    center: [77.5946, 12.9716],
    zoom: 12
  });
});

import arcpy

arcpy.Buffer_analysis("roads", "roads_buffer", "500 meters")

from arcgis.gis import GIS

gis = GIS("home")
item = gis.content.search("title:Roads")[0]
item.download()

