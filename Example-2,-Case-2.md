in this example, we try to read the variable of NetCDF files that are on rotated latitude and longitude. the two main interesting features of this example is the fact that the NetCDF file has;

1. Rotated latitude and longitude
2. the longitude starts from 0 and ends at 360. this is different from the commonly used shapefiles that start from -180 to +180 and the intersection of the two may not work

## Solution 1 - Convert the shapefile from -180 to 180 into 0 to 360 degree

The bow river basin is located in the western hemisphere with negative longitude. The negative longitude should be sum to 360 to be compatible with 0-360 degree. This can easily be done in Matlab:

```
% this is for matlab
shapefile = shaperead('name_of_shapefile');
shapefile.X = shapefile.X +360;
shapewrite (shapefile, 'name_of_shapefile_360');
```

We can use the name_of_shapefile_360 to perform the data extraction from the NetCDF file with rotate latitude and longitude.

```python
nc_name = 'local_dir/TMP01.nc'
shp_name = shp_name = 'local_dir/shp_name.shp' # read the target shapefile
shp_1 = gpd.read_file(shp_name)
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example2/Example2a_basin.jpg)

Finding the box for the region of interested.

```python
box_values = box (shp_name)
print(box_values)
```
Then, we create the mesh from the netCDF for the region of interest and assign geo-referencing to it. This georeferencing should be exactly the same as shp_1 in this case WGS1984.

```python
shp_2 = NetCDF_SHP_lat_lon(nc_name,box_values,'latitude','longitude',False) # False keep the cordinate of the 
shp_2.crs = {'init': 'epsg:4326'} # similar referencing as shp_1
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example2/Example2a_netcdf_shp.jpg)

We intersect the two shapefile to have their portion in each other.

```python
shp_int = intersection_shp (shp_1, shp_2)
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example2/Example2a_intersection.jpg)

We can read the netCDF file for the target latitude and longitude. It should be noted that the ```case=2``` as we are working with rotated lat/lon coordinates.

```python
case = 2
data = area_ave (case, shp_int.S_2_lat, shp_int.S_2_lon, shp_int.AREA_PER_1, nc_name,'TMP_40maboveground','time','latitude','longitude','y','x')
```

knowing the data is in Kelvin

```python
plt.plot(data-273) # to convert the data from Kelvin to Celsius.
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example2/Example2a_temprature.jpg)

## Solution 2 - set the flag as true to convert the netCDF file 0 to 360 degree to -180 to 180

In this solution, everything is similar to solution 1. The difference is only that we read the shp and not shp_1_360 (which is correct to be from 0 to 360) and subsequently, the flag for the ```box``` is set to ```True``` to change 0 to 360 from the netCDF file to -180 to 180 degrees.


## code for solution 1
```python
import matplotlib.pyplot as plt
nc_name = 'local-path/TMP01.nc' # the local directory should be copied and pasted here.
shp_name = 'local-path/Bow_360.shp' # laoding the corrected shapefile for 0 to 360
shp_1 = gpd.read_file(shp_name)
box_values = box (shp_name)
shp_2 = NetCDF_SHP_lat_lon(nc_name,box_values,'latitude','longitude', False) # dont correct the shapefile from nc file
shp_2.crs = {'init': 'epsg:4326'} # assign the georeferencing similar to shp_1
shp_int = intersection_shp (shp_1, shp_2) # intersection
case = 2 # make sure the case is set to 2 as we are working with rotated nc files.
data = area_ave (case, shp_int.S_2_lat, shp_int.S_2_lon, shp_int.AREA_PER_1, nc_name,'TMP_40maboveground','time','latitude','longitude','y','x')
plt.plot(data-273.3) # Kelvin to Celciuse degree
```
## code for solution 2
```python
import matplotlib.pyplot as plt
nc_name = 'local-path/2005/TMP01.nc' # the local directory should be copied and pasted here.
shp_name = 'local-path/Bow.shp' # laoding the corrected shapefile for -180 to 180
shp_1 = gpd.read_file(shp_name)
box_values = box (shp_name)
shp_2 = NetCDF_SHP_lat_lon(nc_name,box_values,'latitude','longitude', True) # correct the shapefile from nc file
shp_2.crs = {'init': 'epsg:4326'} # assign the georeferencing similar to shp_1
shp_int = intersection_shp (shp_1, shp_2) # intersection
case = 2 # make sure the case is set to 2 as we are working with rotated nc files.
data = area_ave (case, shp_int.S_2_lat, shp_int.S_2_lon, shp_int.AREA_PER_1, nc_name,'TMP_40maboveground','time','latitude','longitude','y','x')
plt.plot(data-273.3) # Kelvin to Celciuse degree
```