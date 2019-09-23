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