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
shp_name = shp_name = 'local_dir/shp_name_360.shp' # read the target shapefile
shp_1 = gpd.read_file(shp_name)
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example2/Example2a_basin.jpg)

Finding the box for the region of interested.

```python
box_values = box (shp_name,1) # buffer of 1 degree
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

In this solution, everything is similar to solution 1. The difference is only that we read the shp and not shp_1_360 (which is correct to be from 0 to 360) and subsequently, the flag for the ```NetCDF_SHP_lat_lon``` is set to ```True``` to change 0 to 360 from the netCDF file to -180 to 180 degrees.

So the differences can be summarized as, we read the shapefile that is from -180 to 180 similar to example 1:

```python
shp_name = shp_name = 'local_dir/shp_name_360.shp' # read the target shapefile
shp_1 = gpd.read_file(shp_name)
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example2/Example2b_basin.jpg)

and set the flag to ```True``` for the ```NetCDF_SHP_lat_lon``` function:
```python
shp_2 = NetCDF_SHP_lat_lon(nc_name,box_values,'latitude','longitude', True)
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example2/Example2b_netcdf_shp.jpg)


## code for solution 1
```python
nc_name = 'local_dir/TMP.nc' # the local directory should be copied and pasted here.
shp_name = 'local_dir/Bow_360.shp' # converted shapefile to 0 to 360

shp_1 = gpd.read_file(shp_name)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate
shp_1.plot(facecolor='none', edgecolor='k')

box_values = box (shp_name,1)

shp_2 = NetCDF_SHP_lat_lon(nc_name,box_values,'latitude','longitude', False)
shp_2.crs = {'init': 'epsg:4326'}
shp_2.plot(facecolor='none', edgecolor='k')
plt.savefig('local_dir/netcdf_shp.jpg')

shp_int = intersection_shp (shp_1, shp_2)
shp_int.plot(facecolor='none', edgecolor='k')
plt.savefig('local_dir/intersection.jpg')

lat = np.array(shp_int.S_2_lat) # dataframe to numpy array
lon = np.array(shp_int.S_2_lon) # dataframe to numpy array
W   = np.array(shp_int.AP1N) # dataframe to numpy array

case = 2
data = area_ave (case, lat, lon, W,\
                 nc_name,'TMP_40maboveground','time','latitude','longitude','y','x')

plt.plot(data-273.3)
plt.savefig('local_dir/temprature.jpg')
```
## code for solution 2
```python
nc_name = 'local_dir/TMP.nc' # the local directory should be copied and pasted here.
shp_name = 'local_dir/Bow.shp'

shp_1 = gpd.read_file(shp_name)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate
shp_1.plot(facecolor='none', edgecolor='k')

box_values = box (shp_name,1)

shp_2 = NetCDF_SHP_lat_lon(nc_name,box_values,'latitude','longitude', True)
shp_2.crs = {'init': 'epsg:4326'}
shp_2.plot(facecolor='none', edgecolor='k')
plt.savefig('local_dir/netcdf_shp.jpg')

shp_int = intersection_shp (shp_1, shp_2)
shp_int.plot(facecolor='none', edgecolor='k')
plt.savefig('local_dir/intersection.jpg')

lat = np.array(shp_int.S_2_lat)
lon = np.array(shp_int.S_2_lon)
W   = np.array(shp_int.AP1N)

case = 2
data = area_ave (case, lat, lon, W,\
                 nc_name,'TMP_40maboveground','time','latitude','longitude','y','x')

plt.plot(data-273.3)
plt.savefig('local_dir/temprature.jpg')
```