In this example, we extract the average daily temperature for the year 1990 from [WFDEI](https://agupubs.onlinelibrary.wiley.com/doi/10.1002/2014WR015638) data set for a given shapefile, a basin, in Western Canada.

The data is provided in monthly files. To tell the model to get all the NetCDF file with the name 1990 we can write: 

```python
nc_name = 'local_dir/*1990*.nc' # the local directory should be copied and pasted here.
```

To get the data for 1990s or the entire period one could write:

```python
nc_name = 'local_dir/*199*.nc' # all the nc file for 1990s will be ready (time period ot ten years, 01-01-1990 to 31-12-1999)
nc_name = 'local_dir/*.nc' # all the nc files will be read
```

The next step is to provide the target shapefile.

```python
shp_name = 'local_dir/shp_name.shp'
```

assuming the netcdf lat/lon cofiguration are not changing for the nc file over the period of the interest we can craet the source shapefile by calling the nc file, and the shapefile. To get to that point we call two functions, first of which is ```box```. ```box``` retunrn the min and max latitue and longtiuteu for the given shapefile with buffer of 1 degree. The box will be used in creating the shapefile from the netcdf file. it is not necessary to have a huge shapefile showing the mesh of the gridded data, instead we can only focuse on the region of interest. this also increas the intersection function drastically. 

```python
box_values = box (shp_name)
shp_2 = NetCDF_SHP_lat_lon ('//datastore/GLOBALWATER/giws_research_water_share/ClimateForcing_Data/ClimateForcing_WFDEI/WFDEI_05d24hr/Rainf_daily_WFDEI_CRU/Rainf_daily_WFDEI_CRU_201612.nc',box_values,'lat','lon')
    shp_int = intersection_shp (shp_1, shp_2)
    data = area_ave (shp_int.S_2_lat, shp_int.S_2_lon, shp_int.AREA_PER_1, nc_name,'Tair','tstep','lat','lon')
