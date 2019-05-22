Welcome to the candex wiki!

CANDEX is a collection of functions that allows extraction of the data from a NetCDF file for a given shapefile such as a basin, catchment. It can map gridded data or model output to any given shapefile and provide areas average for a target variable. CANDEX can:

1- read a regular lat/lon gridded data or model to any shapefile

2- read a rotate lat/lon gridded data or model to any shapefile

3- map a non-regular shapefile data, such as Thiessen polygon for example, to any shapefile such as sub-basin.

The code can be used for the following purposes:

1- Calculation of forcing variables, such as precipitation or temperature and other variables for the effortless model set up. This transfer can be from Thiessen polygon or gridded data.

2- Mapping the output of a model to force another model, such as providing the gridded model output in sub-basin for routing.

3- the model is used in the area in which i sloca

advantages of the code:

1- No manual ID is needed. The code needs an ID for any target value but it works with lat/lon instead of ID. this reduce the chance of confusion in mapping the source to sink polygons.

