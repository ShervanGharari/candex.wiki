## Example with a shapefile with many shapes

This example is similar to example 1 with the difference that the shapefile includes many shapes. The strategy here is to loop for the intersect shapes that are from the same shape of the target shapefile.

first we read the name of the NetCDF files and also the shape file

```python
nc_name = '//datastore/GLOBALWATER/giws_research_water_share/ClimateForcing_Data/\
ClimateForcing_WFDEI/WFDEI_05d24hr/Tair_daily_WFDEI/*2010*.nc' # the local directory should be copied and pasted here.
shp_name = 'F:/Intercomparison/VIC_GRU/Erie_subwatershed/4_LEB_boundary_subwatershed.shp'
shp_1 = gpd.read_file(shp_name)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists
```
The we creat the shapefile from the netcdf file assuming that the NetCDF files remains the over time in resolution.
```python
box_value = box (shp_1)
shp_2 = NetCDF_SHP_lat_lon('//datastore/GLOBALWATER/giws_research_water_share/\
ClimateForcing_Data/ClimateForcing_WFDEI/WFDEI_05d24hr/Rainf_daily_WFDEI_CRU/Rainf_daily_WFDEI_CRU_201612.nc',\
                           box_value,'lat','lon',False)
shp_2.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists
```
Then we intersect them:
```python
shp_int = intersection_shp (shp_1, shp_2)
```
we get the unique values of ID from the target shapefile and we loop for them. Here we assume that the target shapes are differentiated by the field OBJECTID in the source file therefore we loop over ```S_1_OBJECTID```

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

```
plt.plot(data_all.transpose())
```

## code
```python
# example for many shapefile
nc_name = 'C:/Users/shg096/Dropbox/Tair_daily_WFDEI_197901.nc'
nc_name = 'C:/Users/shg096/Dropbox/Tair_daily_WFDEI_197901_cropped.nc' # cropped to the region of interest with
#$ ncea -d lat,35.0,50.0 -d lon,-90.0,-70.0 Tair_daily_WFDEI_197901.nc Tair_daily_WFDEI_197901_cropped.nc
#$ cdo sellonlatbox,270,290,35,45 TMP.nc TMP_cropped.nc # for rotated lat lon
shp_name = 'F:/Intercomparison/VIC_GRU/Erie_subwatershed/4_LEB_boundary_subwatershed.shp' # 492 shapes in the shapefile

shp_1 = gpd.read_file(shp_name)
shp_1.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists

box_value = box (shp_1)
print(box_value)
##
shp_2 = NetCDF_SHP_lat_lon('//datastore/GLOBALWATER/giws_research_water_share/ClimateForcing_Data/ClimateForcing_WFDEI/WFDEI_05d24hr/Rainf_daily_WFDEI_CRU/Rainf_daily_WFDEI_CRU_201612.nc',box_value,'lat','lon',False) # assuming all the WFDEI have similar shapefile.
shp_2.crs = {'init': 'epsg:4326'} # setting the cordinate system in case it doesnt exists
#shp_2.plot(facecolor='none', edgecolor='k')

data_all = None
for i in np.arange(shp_1.shape[0]):
    print(i)
    row = shp_1.loc[[i],:]
    ##
    shp_int = intersection_shp (row, shp_2)
    
    case = 1
    data = area_ave (case, shp_int.S_2_lat, shp_int.S_2_lon, shp_int.AREA_PER_1, nc_name,'Tair','tstep','lat','lon','lat','lon')
    plt.plot(data)
    if data_all is not None:
        data_all = np.vstack((data_all, data))
    else:
        data_all = data
```