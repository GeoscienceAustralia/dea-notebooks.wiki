The [DEA Tools documentation](https://knowledge.dea.ga.gov.au/notebooks/Tools/) on the Knowledge Hub is automatically generated from 'docstrings' within the DEA Tools codebase. Therefore, to edit this documentation, you will need to edit the docstrings within these Python code files. This guide will explain how to edit this documentation and also the technical details of how it is generated.

## Edit the documentation

Firstly, here's what you will need to do to edit the documentation for an existing function in the code.

1. Create a new branch. (You'll need to use the same Git workflow as when [editing a DEA Notebook](https://github.com/GeoscienceAustralia/dea-notebooks/wiki/Edit-a-DEA-Notebook).)
1. In the dea-notebooks repository, navigate to [Tools/dea_tools](https://github.com/GeoscienceAustralia/dea-notebooks/tree/stable/Tools/dea_tools). This folder contains a file for each module of the DEA Tools package. You'll notice that each of these files has its own documentation page on the Knowledge Hub.
1. Open any file in your text editor. In this example, we will open `climate.py` which has the documentation page [dea_tools.climate](https://knowledge.dea.ga.gov.au/notebooks/Tools/gen/dea_tools.climate/).
1. Edit any of the docstrings in this file. (Learn about the docstring format below.)
1. Push your changes. Once they are eventually merged into the `stable` branch, the Knowledge Hub will automatically rebuild to display your changes.

Whenever you add a new function to the DEA Tools package, you should remember to write a docstring. Otherwise, the function won't be documented!

| :warning: Warning |
| :--- |
| Whenever you add a new dependency to the project in [setup.py](https://github.com/GeoscienceAustralia/dea-notebooks/blob/stable/Tools/setup.py), you must also remember to add it to [mock_imports.txt](https://github.com/GeoscienceAustralia/dea-notebooks/blob/develop/Tools/mock_imports.txt). Otherwise, pages of the DEA Tools documentation that rely on this dependency will disappear! |

## Docstring format (Numpy)

The docstring format is the syntax for writing docstrings that allows you to define the parameters and return values of functions, as well as other software constructs. The DEA Tools package uses the Numpy format for docstrings (instead of the default 'Restructured Text' format).

Here's an example &mdash; the docstring for the [era5_area_crop](https://knowledge.dea.ga.gov.au/notebooks/Tools/gen/dea_tools.climate/#dea_tools.climate.era5_area_crop) function in the 'climate' module.

```python
def era5_area_crop(ds, lat, lon):
    """
    Crop a dataset containing European Centre for Medium Range Weather
    Forecasts (ECMWF) global climate reanalysis product (ERA5) variables
    to a location.

    The output spatial grid will either include input grid points within
    lat/lon boundaries or the nearest point if none is within the search
    location.

    Parameters
    ----------
    ds : xarray dataset
        A dataset containing ERA5 variables of interest.

    lat : tuple or list
        Latitude range for query.

    lon : tuple or list
        Longitude range for query.

    Returns
    -------
    An xarray dataset containing ERA5 variables for the selected
    location.

    """
```

The docstring contains a summary section followed by a list of `Parameters` followed by a list of `Returns` (return values). To learn more about this format and its various features, see the [Numpy Style Guide](https://numpydoc.readthedocs.io/en/latest/format.html).

## How it works

This section explains the technical details of how the [DEA Tools documentation](https://knowledge.dea.ga.gov.au/notebooks/Tools/) pages are generated on the Knowledge Hub. This site uses several Sphinx extensions to do this.

* [sphinx.ext.autodoc](https://www.sphinx-doc.org/en/master/usage/extensions/autodoc.html) &mdash; The Autodoc extension pulls in the docstrings from the Python modules.
* [sphinx.ext.autosummary](https://www.sphinx-doc.org/en/master/usage/extensions/autosummary.html) &mdash; The Autosummary extension generates lists of links pointing to the various pages and their functions and other software constructs.
* [sphinx.ext.napoleon](https://sphinxcontrib-napoleon.readthedocs.io/en/latest/) &mdash; The Napoleon extension allows us to write docstrings in the Numpy format instead of the default format.

