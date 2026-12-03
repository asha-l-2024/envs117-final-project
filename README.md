# envs117-final-project

This project examines where urban heat might affect pedestrians in San Jose, California. 

To run the code, please uncomment out and run the Google Earth Engine code in Google Earth Engine. Also, add all relevant files mentioned in the data section. Add these to a folder called "data". Then, in Jupyter Lab, select restart and run all cells. 


#Google Earth Engine Code:

# var point = ee.Geometry.Point([-121.86474187208884,37.335122690329236])
# var roi = point.buffer(20000)
# var collection = ee.ImageCollection("LANDSAT/LC08/C02/T1_L2")
#     .filterBounds(roi)
#     .filterDate('2019-09-24', '2019-09-26')
#     .filter(ee.Filter.lt('CLOUD_COVER', 20))
#     .median();

# // Calculate Celsius (Raw * Scale + Offset) - 273.15
# var lst = collection.select('ST_B10')
#     .multiply(0.00341802)
#     .add(149.0)
#     .subtract(273.15)
#     .clip(roi)
    
    

# Map.addLayer(lst, {min: 15, max: 45, palette: ['#313695', '#74add1', '#e0f3f8', '#ffffbf', '#fdae61', '#f46d43', '#a50026']}, 'LST (°C)');

# Export.image.toDrive({
#   image: lst,
#   description: 'LST_SanJose_2019_09',
#   folder: 'EarthEngine_Exports',
#   region: roi,
#   scale: 30,
#   crs: 'EPSG:2227',
#   maxPixels: 1e9
# });
