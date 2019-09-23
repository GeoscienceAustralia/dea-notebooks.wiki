For anyone putting together notebooks that use Collection Upgrade/Collection 3 Landsat, the product names are:
* `ga_ls5t_ard_3` (Landsat 5 ARD)
* `ga_ls7e_ard_3` (Landsat 7 ARD)
* `ga_ls8c_ard_3` (Landsat 8 ARD)

The Collection 3 samples on the NCI are stored in a different database, so for now we can use the `try/except` below to connect to the datacube differently on both the NCI and the Sandbox (we'll hopefully just be able to connect using dc = datacube.Datacube(app='Collection_3') in the future):

```
import datacube

# Temporary solution to connecting to datacube to account for 
# Collection 3 data being in a different database on the NCI
try:
    dc = datacube.Datacube(app='Collection_3', env='c3-samples')
except:
    dc = datacube.Datacube(app='Collection_3')

# Set up analysis data query. Compared to Collection 2, we need to 
# specify an 'output_crs' and 'resolution' (like Sentinel 2)
query = {'x': (142.20, 142.24),
         'y': (-32.44, -32.48),
         'time': ('1989-01-01', '1989-02-01'),
         'measurements': ['nbart_blue', 'fmask'],        
         'output_crs': 'EPSG:3577',
         'resolution': (-30, 30)}

# Load data
data = dc.load(product = 'ga_ls5t_ard_3', 
               group_by = 'solar_day', 
               **query)

print(data)
```
```
<xarray.Dataset>
Dimensions:     (time: 3, x: 137, y: 159)
Coordinates:
  * time        (time) datetime64[ns] 1989-01-13T23:50:33.098754 ... 1989-01-29T23:50:25.082071
  * y           (y) float64 -3.575e+06 -3.575e+06 ... -3.579e+06 -3.579e+06
  * x           (x) float64 9.5e+05 9.5e+05 9.5e+05 ... 9.54e+05 9.54e+05
Data variables:
    nbart_blue  (time, y, x) int16 1257 1242 1273 1288 ... 1322 1306 1273 1290
    fmask       (time, y, x) uint8 5 5 5 5 5 5 5 5 5 5 5 ... 5 5 5 5 5 5 5 5 5 5
Attributes:
    crs:      EPSG:3577
```