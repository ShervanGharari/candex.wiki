## Example with a shapefile with many shapes

This example is similar to example 1 with the difference that the shapefile includes many shapes. The strategy here is to loop for the intersect shapes that are from the same shape of the target shapefile.

First, we read the name of the NetCDF files and also the shape file

```python
nc_name = 'local_dir/*2010*.nc' # the local directory should be copied and pasted here, data from 2010
shp_name = 'local_dir/Lake_Erie.shp'
shp_1 = gpd.read_file(shp_name)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example4/Example4_basin.jpg)

The we creat the shapefile from the netcdf file assuming that the NetCDF files remains the over time in resolution.
```python
box_value = box (shp_1, 1) # buffer of 1 degree
shp_2 = NetCDF_SHP_lat_lon('local_dir/Rainf_daily_WFDEI_CRU_201612.nc',box_value,'lat','lon',False)
shp_2.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example4/Example4_netcdf_shp.jpg)

Then we intersect them:
```python
shp_int = intersection_shp (shp_1, shp_2)
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example4/Example4_intersection.jpg)

we get the unique values of ID from the target shapefile and we loop for them. Here we assume that the target shapes are differentiated by the field OBJECTID in the source file, therefore, we loop over ```S_1_OBJECTID```

```python
IDs_from_int = np.unique(shp_int['S_1_OBJECTID'])

data_all = None

for i in IDs_from_int:
    
    shp_temp = shp_int.loc[shp_int['S_1_OBJECTID'] == i]
    
    lat = np.array(shp_temp.S_2_lat)
    lon = np.array(shp_temp.S_2_lon)
    W   = np.array(shp_temp.AP1N)

    case = 1
    data = area_ave (case, lat, lon, W,\
                     nc_name,'Tair','tstep','lat','lon','lat','lon')
    if data_all is not None:
        data_all = np.vstack((data_all, data))
    else:
        data_all = data
```

```python
plt.plot(data_all.transpose()-273.3)
```
![image](https://github.com/ShervanGharari/candex/blob/master/figures/example4/Example4_temprature.jpg)

## code
```python
# example for many shapefile
nc_name = 'local_dir/*2010*.nc' # the local directory should be copied and pasted here.
shp_name = 'local_dir/Lake_Erie.shp'
shp_1 = gpd.read_file(shp_name)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists

box_value = box (shp_1,1)
shp_2 = NetCDF_SHP_lat_lon('local_dir/Rainf_daily_WFDEI_CRU_201612.nc',box_value,'lat','lon',False)
shp_2.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists

shp_int = intersection_shp (shp_1, shp_2)

IDs_from_int = np.unique(shp_int['S_1_OBJECTID'])

data_all = None

for i in IDs_from_int:
    shp_temp = shp_int.loc[shp_int['S_1_OBJECTID'] == i]
    
    lat = np.array(shp_temp.S_2_lat)
    lon = np.array(shp_temp.S_2_lon)
    W   = np.array(shp_temp.AP1N)

    case = 1
    data = area_ave (case, lat, lon, W,\
                     nc_name,'Tair','tstep','lat','lon','lat','lon')
    if data_all is not None:
        data_all = np.vstack((data_all, data))
    else:
        data_all = data

plt.plot(data_all.transpose()-273.3)
```