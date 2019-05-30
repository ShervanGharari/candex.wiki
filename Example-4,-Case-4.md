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