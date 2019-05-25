in this example, we try to read the variable of NetCDF files that are on rotated latitude and longitude. the two main interesting features of this example is the fact that the NetCDF file has;

1. Rotated latitude and longitude
2. the longitude starts from 0 and ends at 360. this is different from the commonly used shapefiles that start from -180 to +180 and the intersection of the two may not work

## way 1 to convert the shapefile from -180-180 to 0-360 degree

the bow river basin is located in the western hemisphere with negative longitude. The negative longitude should be sum to 360 to be compatible with 0-360 degree. This can easily be done in Matlab:

```
shapefile = shaperead('name_of_shapefile');
shapefile.X = shapefile.X +360;
shapewrite (shapefile, 'name_of_shapefile_360');
```

We can use the name_of_shapefile_360 to perform the data extraction from the NetCDF file with rotate latitutde and longtitute.

```python
nc_name = 'local_dir/*1990*.nc'
shp_name = shp_name = 'local_dir/shp_name.shp' # read the target shapefile
shp_1 = gpd.read_file(shp_name)
```

```python
#print(shp_1.crs)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate
```

```python
box_values = box (shp_name)
print(box_values)
```


```python
shp_2 = NetCDF_SHP_lat_lon(nc_name,box_values,'latitude','longitude')
#shp_2.crs = {'init': 'epsg:4326'}
```

```python
shp_int = intersection_shp (shp_1, shp_2)
```



```python
case = 2
data = area_ave (case, shp_int.S_2_lat, shp_int.S_2_lon, shp_int.AREA_PER_1, nc_name,'TMP_40maboveground','time','latitude','longitude','y','x')
```

```python
plt.plot(data-273)
```


## way to convert the modeling approach to the modeling approach
 