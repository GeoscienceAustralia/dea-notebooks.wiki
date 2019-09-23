## Meeting goals: get Katey's WoFs and stream gauge notebook up onto the DEA Sandbox, and see what bugs we find!

- the notebooks (Katey's wofs and stream gauge) notebook and it's associated data file (in CSV) were uploaded to the sandbox using the upload button 
- several issues were logged (see below)
- stretch goals: plug the BoM's Stream Observation Service webservice through into this notebook later

## Issues:
- first issue encountered was that the `digitalearthau` module is not pre-loaded in the sandbox environment. Added to issue #344 "https://github.com/GeoscienceAustralia/dea-notebooks/issues/344" .Short term fix is to open a terminal and pip install --user digitalearthau

- second issue was that dc.load on the Sandbox threw an error about crs and resolution.
Dave: @GypsyBojangles Product definition for Collection 2 wofs has issues. Need to specify output_crs and resolution now, and did not need to in the past. Fix: log the bug with dea-config, it's a bug with the AWS product definitions. Add the 'output_crs' and 'resolution' parameters into load_ard?. (do this as exception handling for collection 2?)   https://github.com/GeoscienceAustralia/dea-config/issues/405 