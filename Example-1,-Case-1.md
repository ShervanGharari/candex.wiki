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