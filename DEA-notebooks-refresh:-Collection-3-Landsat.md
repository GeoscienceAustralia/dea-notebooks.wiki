For anyone putting together notebooks that use Collection Upgrade/Collection 3 Landsat, the product names are:
* `ga_ls5t_ard_3` (Landsat 5 ARD)
* `ga_ls7e_ard_3` (Landsat 7 ARD)
* `ga_ls8c_ard_3` (Landsat 8 ARD)

The Collection 3 samples on the NCI are stored in a different database, so this code can be used to get access to the data on both the NCI and the Sandbox (we'll hopefully just be able to connect using dc = datacube.Datacube(app='Collection_3') in the future):

```
try:
    dc = datacube.Datacube(app='Collection_3', env='c3-samples')
except:
    dc = datacube.Datacube(app='Collection_3')
```