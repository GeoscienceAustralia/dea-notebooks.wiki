# Digital Earth Australia

**[Digital Earth Australia (DEA) is a program of Geoscience Australia, an agency of the Australian Government.](https://www.dea.ga.gov.au/about)** We create free and open satellite data products for the benefit of Australia. 

In the coastal space, this includes [annual shoreline and coastal erosion mapping](https://www.dea.ga.gov.au/products/dea-coastlines) along the entire Australian coastline, [extent and elevation maps of Australia's intertidal zone](https://www.dea.ga.gov.au/products/dea-intertidal-elevation), [annual mangrove extent and canopy cover data](https://www.dea.ga.gov.au/products/dea-mangrove), and specially-processed satellite imagery that reveals [how Australia's coastal environments change between low and high tide](https://www.dea.ga.gov.au/products/dea-high-low).

[![Foo](https://user-images.githubusercontent.com/17680388/180677164-aae24619-8de2-4ae8-9a0c-a5876dabf6ff.png)](https://www.dea.ga.gov.au/products/sea-ocean-coast)

# Express Course structure
* **13:30 – 14:00 AEST** [Part 1: Exploring data with DEA Maps](#part-1-exploring-data-with-dea-maps)
* **14:00 – 14:10 AEST** [Part 2: DEA Coastlines](#part-2-dea-coastlines)
* **14:10 – 14:15 AEST** [Break _(optional: register for DEA Sandbox)_](#break---5-minutes)
* **14:15 – 14:45 AEST** [Part 3: Analysing data in the cloud with the DEA Sandbox](#part-3-analysing-data-in-the-cloud-with-the-dea-sandbox)

<br>

***

# Part 1: Exploring data with DEA Maps

[Digital Earth Australia (DEA) Maps](https://maps.dea.ga.gov.au/) is a website for interactive map-based access to DEA's satellite data products.

## 1A. Getting started with DEA Maps
To explore the data available on DEA Maps:

1. Launch DEA Maps: https://maps.dea.ga.gov.au/. A pop-up window will appear:

![image](https://user-images.githubusercontent.com/17680388/180678868-ddcbcedb-c405-4bc8-9c5b-88c39f648d47.png)

2. Click `Take the tour`. A series of pop-up tips will appear explaining how to use the main features of DEA Maps. Click `Next` to proceed to the next tip, then finally `Finish` to complete the tour.

![image](https://user-images.githubusercontent.com/17680388/180678907-d7d4e269-45ad-40af-aeb5-95c80f944a5b.png)

3. Once the tour is complete, experiment with scrolling and zooming in and out of the map (use your mouse wheel, double click, or click the `+` or `-` buttons on the top right). For this example, zoom in to Roebuck Bay, Western Australia.

> **Note:** You can also zoom to a location by typing into the `Search for locations` box on the top-left, then clicking on your location in the drop-down menu. Try this with "Roebuck Bay".

![image](https://user-images.githubusercontent.com/17680388/180699332-3d4240d5-85ec-4929-b118-baff444154d8.png)

## 1B. Adding satellite data to the map
We can now add our first data to the map. In this example, we will load satellite imagery from the Copernicus Sentinel-2 satellites, which have captured imagery at 10 metre resolution since 2015:

1. Click `Explore map data` on the top-left. This will bring up a view of the DEA data catalogue.

![image](https://user-images.githubusercontent.com/17680388/180698845-5d1428dd-fb4e-4c24-8cc6-499b9461f505.png)

2. First, click on `Satellite data` to open this folder, then click on the **DEA Surface Reflectance (Sentinel-2)** product. This will show you a preview of the data we are about to load. When you are ready, click `Add to the map`.

![image](https://user-images.githubusercontent.com/17680388/180699494-52afc0b1-473d-4014-bbf5-20081c9bedb0.png)

3. The **DEA Surface Reflectance (Sentinel-2)** product will now be added to the "workbench" on the left of the screen. At this point, satellite data may not display on the map - this may be because there were no Sentinel-2 images captured over this location on the selected day. To filter our satellite data to all images captured at this location, click `Filter by location`, then click on the map. You will see the filter applied in blue in the workbench on the left.

![image](https://user-images.githubusercontent.com/17680388/180699780-67fa7be5-3229-475a-803c-ce3da6950847.png)

4. Sentinel-2 satellite data will now appear on the map. To view imagery for a different date, select a new time by clicking on the date in the workbench, or drag the time slider along the bottom of the map window.

![image](https://user-images.githubusercontent.com/17680388/180699930-ec61fc18-f773-40bd-a67a-a3e9134ac7a6.png)

> **Note:** The time slider can also be used to animate satellite imagery. Click the arrow "Play" button to the left of the time slider, and control the speed of the animation using the "Play faster" and "Play slower" buttons.

### Changing styles
Data on DEA Maps often contains multiple layers for each product that can be visualised to reveal important information about the Australian coastal zone. To view these layers:

1. Load a satellite dataset into your workbench and filter it to your location (e.g. follow the [Adding satellite data to the map instructions](#adding-satellite-data-to-the-map) example above). Click the white box below `Styles` to bring up a list of available styles for the dataset.

![image](https://user-images.githubusercontent.com/17680388/180700796-caabdd0c-8986-4153-bb77-52b37a7e3fc1.png)

2. From this menu, click `False colour - Green, SWIR, NIR`. This will display a false colour view of the satellite imagery that uses wavelengths of light that are invisible to the human eye (near and short-wave infrared). For example, water is highlighted in deep blue, while growing vegetation is shown in bright green.

> **Task:** Zoom in to locate a mangrove forest north-east of Broome, and compare how mangrove vegetation appears in `Simple RGB` and `False colour`.

![image](https://user-images.githubusercontent.com/17680388/180701322-8780f803-40ff-4627-9950-214e00543ee1.png)

### Going further back in time with Landsat
Sentinel-2 imagery goes back to 2015. However, to understand Australia's changing coastal environments, we often need longer-term data that covers recent decades. For this, we can use lower resolution (30 metre) data from the Landsat satellites which have captured regular data over Australia since 1986:

1. Follow the [Adding satellite data to the map instructions](#adding-satellite-data-to-the-map) above, but this time select the **DEA Surface Reflectance (Landsat)** product. Once it is added to the map, use the "Filter by location" tool to filter the satellite data to Roebuck Bay.

![image](https://user-images.githubusercontent.com/17680388/180702754-4792a5ec-4b2b-461d-b213-863f212c699f.png)

2. Use the date selector on the workbench or the timeline slider beneath the map to explore Landsat imagery from 1986 to 2022. The imagery will appear lower more pixelated than Sentinel-2 imagery due to the lower resolution (30 metre vs 10 metre pixels); to compare the imagery, try toggling the **DEA Surface Reflectance (Landsat)** layer on and off using the checkbox on the workbench:

![image](https://user-images.githubusercontent.com/17680388/180704728-ce2ca662-36a5-4d1b-af9b-1192b84b11c7.png)

> **Note:** Some imagery between 2003 and 2022 will be affected by horizontal stripes of missing data, due to an instrument failure on Landsat 7. 

## 1C. Controlling for tide

As you explored different satellite images from across the past few decades, you may have noticed these capture the coastline across a wide range of tide conditions. For example, at low tide Sentinel-2 and Landsat capture large areas of exposed tidal flats that are completely obscured at high tide. The effect of tide can make it extremely difficult to monitor coastal environments using satellite imagery - but by combining satellite data with information from tide modelling, we can provide powerful new insights into our coastlines.

1. First click `Remove all` to clear our map workbench:

![image](https://user-images.githubusercontent.com/17680388/180705934-4073d1a1-2826-42fa-8e4d-14f134e507b3.png)

2. As before, click `Explore map data` to open the data catalogue, but this time navigate to `Sea, ocean and coast`, then `DEA High and Low Tide Imagery (HLTC)`. Click on **DEA Low Tide Imagery (Landsat)** product and then click `Add to the map`, then repeat this process for the **DEA High Tide Imagery (Landsat)** product.

![image](https://user-images.githubusercontent.com/17680388/180707206-3e566e8f-4c41-474a-a838-1b6846c971fa.png)

### Comparing low and high tide data using the Compare tool
The two products we have loaded into our workbench provide clean, cloud-free data of how the coastal zone appears at the lowest and highest 20% of tides. To compare them, we can use the built-in `Compare` tool:

1. On the right of the map, click the `Compare` button:

![image](https://user-images.githubusercontent.com/17680388/180709136-0ce3b8e2-12df-4723-a5ba-8eaf9e38f734.png)

2. A screen splitter will appear at the centre of the map. The workbench has also updated with orange labels to show that one of our layers will now be shown on the `Left` of the screen, and the other layer shown on the `Right`. Using your mouse, you can now grab the screen splitter in the centre of the screen, and swipe from side to side to compare our low and high tide imagery side-by-side:

![image](https://user-images.githubusercontent.com/17680388/180709012-47eb1851-4379-444f-87ab-969f65df1306.png)

> **Task:** Using the instructions under [Changing styles](#changing-styles), swap the styles of our low and high tide imagery to `False colour` or any other option in the list, then compare them using the screen splitter.

### DEA Intertidal Elevation
As you compare the **DEA Low Tide Imagery (Landsat)** and **DEA High Tide Imagery (Landsat)** products, you will have seen how they clearly highlight the area of the coastline between low and high tide: the intertidal zone.

Using a similar approach of filtering satellite data from specific ranges of the tide, we can isolate the extents of the intertidal zone from low to high tide. Additionally, by attributing each pixel with modelled tide heights, we can also estimate the exact height at which each pixel is exposed and inundated by tidal flows. This underpins the **DEA Intertidal Elevation** product, which provides data on the elevation and extent of Australia's intertidal zone at continental scale.

1. To load intertidal data, click `Explore map data`, then navigate to `Sea, ocean and coast`, then `DEA Intertidal (ITEM, NIDEM)`. When ready, click on the **DEA Intertidal Elevation (Landsat)**, then `Add to the map`.

![image](https://user-images.githubusercontent.com/17680388/180901861-2c390b02-8916-4ea1-803f-0e604a7b3cce.png)

2. Intertidal elevation data should now have been added to the map. Depending on your preference, set this layer to show on either the `Left` or `Right` of the splitter, or set it to `Both` to show on both sides:

![image](https://user-images.githubusercontent.com/17680388/180902131-5470da7c-7dfa-42ba-a00d-3bc995f43513.png)

3. Click on the yellow-green-blue intertidal pixels to obtain an estimate of the elevation of each pixel relative to Mean Sea Level:

![image](https://user-images.githubusercontent.com/17680388/180920575-68194cb1-f7ec-4669-a606-a90093bfb1fd.png)

## 1D. Sharing, exporting, downloading
DEA Maps allows you to easily create print-friendly views of satellite data for sharing outside the interactive website. It also allows you to create custom "share links" which preserve the exact layers you have loaded into the map.

### Creating a share link
1. Load one or more satellite datasets into your workbench (e.g. follow any of the instructions above). Click `Share / Print` at the top-right of the map.

2. Click `Copy` to copy a customised share link to your clipboard. When opened, this link will contain an identical view of the map containing all the layers you have loaded into the map.

![image](https://user-images.githubusercontent.com/17680388/180916889-0d76f848-e172-4b15-a72b-cf0a320d535a.png)

### Downloading a high quality image
1. After clicking `Share / Print` at the top-right of the map, click `Download map (png)` to download the current map view as a PNG image file.

![image](https://user-images.githubusercontent.com/17680388/180917298-b79bcd5a-1e9a-428d-bf8b-1ca04ac72f11.png)

### Exporting data

> **Note**: This method is suitable for exporting small areas of data (e.g. 10 x 10 km). For larger data loads, please use the DEA Sandbox instead ([see Part 2](#part-3-analysing-data-in-the-cloud-with-the-dea-sandbox))

To export data directly from DEA Maps for use in GIS software:

1. Load a dataset into your workbench. Click the three vertical dots on the dataset (`Show more actions`), then click `Export`.

![image](https://user-images.githubusercontent.com/17680388/180917665-c3d47163-56b2-4f38-9d99-2395c41d44e3.png)

2. Follow the instructions in the pop-up by clicking twice on the map to draw a rectangle. When done, press `Download extent`.

3. Data for this extent will be downloaded to your PC as a georeferenced GeoTIFF file. This data can now be loaded into GIS software like QGIS or ArcGIS.

![image](https://user-images.githubusercontent.com/17680388/180918444-68a54820-4ccb-474d-9d9e-e2e551c9e6ed.png)

<br>

***

# Part 2: DEA Coastlines

The previous examples demonstrate how tide modelling can be compared with satellite imagery to learn more about the extent and topography of the intertidal zone. Information about tides can also be used to help map how Australia's coastline has changed over the past three decades. By controlling for the effects of tide, we can more accurately identify hotspots of coastal erosion and growth through time captured in satellite imagery. 

The **DEA Coastlines** product combines satellite data with tidal modelling to map the position of the Australian coastline at mean sea level annually since 1988. To explore the data:

1. Close the previous DEA Maps tab, and visit the custom DEA Maps story map: https://maps.dea.ga.gov.au/story/DEACoastlines

2. When the map loads, follow along with the story map using the `Next` arrow. The map will automatically zoom in to explain each of the layers that make up the **DEA Coastlines** data product.

![image](https://user-images.githubusercontent.com/17680388/180927239-53e64f10-f4fa-4bd3-8cae-1fb43c55c4c0.png)

3. When you have completed the story map, click `Explore map data`, then `Sea, ocean and coast`, then `DEA Coastlines`, then `Supplementary layers` to explore additional coastal data that can be loaded into the map: 

![image](https://user-images.githubusercontent.com/17680388/180927616-4db0bf85-849d-4947-985c-e48e1f86da34.png)

4. For example, we could load in **Primary compartments** data from the `Australian Coastal Sediment Compartments` subfolder, and show these sediment compartments over the top of our coastal change data:

![image](https://user-images.githubusercontent.com/17680388/180932152-08a5cbe4-7c46-41f9-8ad8-2a7147ba7f2a.png)




***

<br>
 
> # _BREAK - 5 minutes_

> _Get registered on the DEA Sandbox ([see below](#registering-for-the-dea-sandbox)), explore DEA Maps, or ask questions!_

<br>

***

# Part 3: Analysing data in the cloud with the DEA Sandbox

##  3A. Registering for the DEA Sandbox

The Digital Earth Australia (DEA) Sandbox is a learning and analysis environment for getting started with DEA data and our [Open Data Cube](https://www.dea.ga.gov.au/about/open-data-cube). As well as a Beginner's guide, it includes worked examples for loading DEA's satellite data and coastal products.

**Follow [the instructions here to register for the Digital Earth Australia Sandbox](https://docs.dea.ga.gov.au/setup/Sandbox/sandbox.html#register).** A verification code will be sent to the email address you register with.

![image](https://user-images.githubusercontent.com/17680388/180675589-409bd4f7-e4d8-4538-961b-dd4fc4038a5e.png)

After signing in, the DEA Sandbox will prepare an interactive environment for you. All necessary software is provided as part of this environment, so no additional installation or configuration is required.

## 3B. Getting started with the DEA Sandbox

The DEA Sandbox runs "Jupyter Notebooks", which can include interactive Python code or widgets. These "notebooks" often include a mixture of code and supporting documentation.

The Sandbox interface consists of the main work area (right-hand panel), the left sidebar (containing a file browser and other useful features), and a menu bar along the top. The main work area is where Jupyter notebooks will be displayed once opened. By default, the Launcher is displayed, which allows you to create new files.

![](https://docs.dea.ga.gov.au/_images/sandbox-jupyterlab-startup.png)

To open your first Jupyter Notebook:

1. On the file browser on the left, double click on `DEA_datasets`, then double click on `DEA Coastlines.ipynb`. The notebook will appear on the main work area on the right:

![Imgur](https://i.imgur.com/bkQR6rZ.jpg)

2. Jupyter Notebooks work by "running" cells containing code. To run a cell, scroll down and click inside the box beneath `Load packages`. This cell will load in code that we need for our analysis. When ready, click the small arrow above the notebook (▶), or type `Shift enter`.

![](https://i.imgur.com/gqBHuYc.jpg)

3. The empty `[ ]` to the left of the cell will first change to an asterisk `[*]` to show the cell is running, then change to a number `[1]` that tells you that the cell has run successfully:

![](https://i.ibb.co/BZ49F1K/sandbox-coastlines-3.jpg)

4. Follow along with the content in the notebook, starting with `Loading DEA Coastlines data` and pressing `Shift-Enter` (or the ▶ button) to run cells. These sections show how to load DEA Coastlines data for a specific lat-lon box. 

## 3C. Extracting coastal change using the interactive DEA Coastlines app

1. Once you have had some practice running cells, proceed to the `DEA Coastlines analysis tools` section. This section includes an interactive analysis tool for extracting coastal change data from DEA Coastlines using an interactive map. Read the instructions under `Extract shoreline data by coastal transect`, then run the cell containing `deacoastlines.transect_app()` to launch the interactive app:

![](https://i.ibb.co/8PBNQgL/sandbox-coastlines-4.jpg)

2. Zoom in on the map and use the `Draw a polyline` tool on the left to draw a transect so that it crosses through a set of shorelines (see example below). Transects should be drawn in a consistent direction, e.g. starting on land and finishing over water. This ensures that results can be compared between transects.

![](https://docs.dea.ga.gov.au/_images/deacoastlines_transect.jpg)

3. Press `Finish` when you are happy with the line, then press `Extract shoreline data`. A graph will appear below the map showing distances along the transect to each annual shoreline (distances will be measured from the start of the transect line you drew above).

### Extracting coastal data along multiple transects

1. We can also extract coastal change information in bulk for a dataset containing multiple coastal transects. To try this functionality, download one of these transect files to your PC:

* [test_a.geojson](https://drive.google.com/uc?export=download&id=1sObjAxW5Jqvh6Qg_sYrs97T0Qf1-qnz-)
* [test_b.geojson](https://drive.google.com/uc?export=download&id=1n6SHK8Rs1Z_c5Aq3m0Rm9mJc6kxOmd9E)

2. Under the `Advanced` heading, click `Upload`. Locate one of the files above on your PC, then click `Open`.

![](https://i.ibb.co/Yybz5cW/sandbox-coastlines-5.jpg)

3. The map will automatically zoom to the extent of the transect data. Once you are ready, press `Extract shoreline data`. The resulting graph will now contain data on coastal change across the past 30 years for every transect in the dataset.

![](https://i.ibb.co/ySDmVkB/sandbox-coastlines-6.jpg)

## 3D. Other useful notebooks and apps

Interactive apps (no coding required):

* [Real_world_examples > Exporting_satellite_images.ipynb](https://docs.dea.ga.gov.au/notebooks/Real_world_examples/Exporting_satellite_images.html): An interactive app for exporting high quality images of satellite imagery
* [Real_world_examples > Generating_satellite_animations.ipynb](https://docs.dea.ga.gov.au/notebooks/Real_world_examples/Generating_satellite_animations.html): An interactive app for exporting time-series satellite imagery animations

Code notebooks:

* [DEA_datasets > DEA_High_and_Low_Tide_Imagery.ipynb](https://docs.dea.ga.gov.au/notebooks/DEA_datasets/DEA_High_and_Low_Tide_Imagery.html): Introduction to loading data from the **DEA High and Low Tide Imagery** products
* [Frequently_used_code > Tidal_modelling.ipynb](https://docs.dea.ga.gov.au/notebooks/Frequently_used_code/Tidal_modelling.html): Example code for combining satellite data with tide modelling
* [Real_world_examples > Coastal_erosion.ipynb](https://docs.dea.ga.gov.au/notebooks/Real_world_examples/Coastal_erosion.html): Example code for extracting custom shoreline data from Landsat imagery
* [Real_world_examples > Intertidal_elevation.ipynb](https://docs.dea.ga.gov.au/notebooks/Real_world_examples/Intertidal_elevation.html): Example code for generating intertidal elevation data from Landsat imagery

# Useful resources

* [DEA website](https://www.dea.ga.gov.au/)
* [DEA technical user guide](https://docs.dea.ga.gov.au/)
* [DEA Jupyter Notebooks Github repository](https://github.com/GeoscienceAustralia/dea-notebooks/)
* [Open Data Cube Slack channel](https://join.slack.com/t/opendatacube/shared_invite/zt-1d83om2us-Iu7LeC3iSaNYF8IjEAw8Yg) (super helpful for any technical questions)

Or get in touch directly! earth.observation@ga.gov.au
