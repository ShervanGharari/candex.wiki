In this example, we extract the average daily temperature for 1990s from [WFDEI](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/2014WR015638) data set for a given shapefile, a basin, in Western Canada.

The data is provided in monthly files. To tell the model to get all the NetCDF file with the name 1990s we can write: 

```python
# all the nc file for 1990s will be read (time period of ten years, 01-01-1990 to 31-12-1999)
nc_name = 'local_dir/*199*.nc' # the local directory should be copied and pasted here.
```

To get the data for 1990 or the entire period one could write:

```python
nc_name = 'local_dir/*1990*.nc'
nc_name = 'local_dir/*.nc' # all the nc files will be read
```

The next step is to provide the target shapefile.

```python
shp_name = 'local_dir/shp_name.shp' # read the target shapefile
shp_1 = geopandas.read_file(shp_name)
```

In this example, the target shapefile only have one element. The ```read_netcdf_lat_lon``` can only work with a shapefile with one element. We will work with a higher number of shapefile in another example.


We recommend that target shapefile, shp_1 includes three fields representing latitude, longitude and ID of the shape it contains. The latitude and longitude are important for saving the result in a NetCDF format and doing further analyses or manipulation on the data with the function of this package. We can check this by ```print```.

```python
print(shp_1)
```

```python
 Station                StationNam    Stn_UID      Shp_Area  Shp_Perime  \
0  05BN012  BOW RIVER NEAR THE MOUTH  05BN012_1  25278.006752  1649.59882   

                                            geometry  
0  POLYGON ((-116.4585412844445 51.72693181550093...  
```

We can visualize the basin shapefile:

```python
shp_1.plot(facecolor='none', edgecolor='k')
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example1/Example1_bow_shp.jpg)

assuming the NetCDF latitude/longitude configuration are not changing for the NetCDF file over the period of the interest we can create the source shapefile by calling the NetCDF file, and the shapefile. To get to that point we call two functions, first of which is ```box```. ```box``` return the min and max latitude and longitude for the given shapefile with a buffer of 1 degree. The box will be used in creating the shapefile from the NetCDF file. it is not necessary to have a huge shapefile showing the mesh of the gridded data, instead, we can only focus on the region of interest. This also decreases the needed time for ```intersection_shp``` function drastically. the second function is ```NetCDF_SHP_lat_lon``` that read the name of a NetCDF file, the box value and the name of the variable latitude and longitude specified in the NetCDF file. In this example as the spatial resolution of the file are all the same we can give the name of the NetCDF files, ```box_values``` and the name of the latitude and longitude variables which are ```lat``` and ```lon``` respectively.

```python
box_values = box (shp_name,1) # buffer of 1 degree
shp_2 = NetCDF_SHP_lat_lon('local_dir/Rainf_daily_WFDEI_CRU_201612.nc',box_values,'lat','lon',False)
```
This shapefile will show the grid of the NetCDF file in the box of interest.

![image](https://github.com/ShervanGharari/candex/blob/master/figures/example1/Example1_netcdf_shp.jpg)

the next step it to intersect the two shapefile, the shapefile of the basin and the shapefile of the NetCDF file, with ```intersection_shp``` function. The function doesn't really care about the order of the shapefile but the order is important for the future functions that will read the NetCDF files.

```python
shp_int = intersection_shp (shp_1, shp_2)
``` 
The intersection shapefile look like:

![image](https://github.com/ShervanGharari/candex/blob/master/figures/example1/Example1_int_shp.jpg)

This function provides all the intersection elements, their field from the first and second shapefile, shp_1 and shp_2. the function also returns the area and per cent of each intersected shapefile in the shp_1 and shp_2. we can show the field of the intersection function by using ```print```:

Next, we call the function area_ave. area_ave, takes in many inputs including the target latitude and longitude that should be read from the NetCDF file, the weight which is assigned to that latitude and longitude, nc_name that it should iterate for, the variable name, in this case, air temperature, 'Tair', the name of time dimensions, in this case 'tstep', name of latitude and longitude dimension, for this case ```lat``` and ```lon```, the name of the variable latitude and longitude, in this case ```lat``` and ```lon```. To get this information look [here] (https://github.com/ShervanGharari/Quick_Start_for_NetCDF/wiki/Reading-and-writing-of-NetCDF-files). Most importantly, the case number should be provided. As our case is a gridded data set with dimensions, ```lon*lat*time``` or ```time*lat*lon``` togheter with 1-dimensional latitude and longitude we should set case as 1:

```python
lat = np.array(shp_int.S_2_lat) # from data frame to numpy array
lon = np.array(shp_int.S_2_lon) # from data frame to numpy array
W   = np.array(shp_int.AP1N) # from data frame to numpy array

case = 1
data = area_ave (case, lat, lon, W,\
                 nc_name,'Tair','tstep','lat','lon','lat','lon')
```

If everything goes fine the data should contain 3652 days of temperature that is an average temperature of the Bow basin in Western Canada.

The data can be plotted as well:

```python
import matplotlib.pyplot as plt # calling the package for plotting
plt.plot(data-273) # the original data is in Kelvin and we convert it to degree Celsius for plotting by subtracting 273
```

![image](https://github.com/ShervanGharari/candex/blob/master/figures/example1/Example1_temprature.jpg)


# code
```python
nc_name = 'local_dir/*199*.nc' # the local directory should be copied and pasted here.
shp_name = 'local_dir/Bow.shp'
shp_1 = gpd.read_file(shp_name)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesn't exists
print(shp_1)
shp_1.plot(facecolor='none', edgecolor='k')
plt.savefig('local_dir/bow_shp.jpg')
box_values = box (shp_name,1)
print(box_values)
##
shp_2 = NetCDF_SHP_lat_lon('local_dir/Rainf_daily_WFDEI_CRU_201612.nc',box_values,'lat','lon',False)
shp_2.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists
shp_2.plot(facecolor='none', edgecolor='k')
plt.savefig('local_dir/netcdf_shp.jpg')
##

shp_int = intersection_shp (shp_1, shp_2)
shp_int.plot(facecolor='none', edgecolor='k')
plt.savefig('local_dir/int_shp.jpg')
print(shp_int.columns)


lat = np.array(shp_int.S_2_lat)
lon = np.array(shp_int.S_2_lon)
W   = np.array(shp_int.AP1N)

case = 1
data = area_ave (case, lat, lon, W,\
                 nc_name,'Tair','tstep','lat','lon','lat','lon')

plt.plot(data-273)
plt.savefig('local_dir/temprature.jpg')
```