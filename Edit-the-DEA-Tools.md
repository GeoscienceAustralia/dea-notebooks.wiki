This guide will give you some helpful advice for editing the [DEA Tools Python package](https://github.com/GeoscienceAustralia/dea-notebooks/tree/stable/Tools) and its accompanying [library documentation](https://docs.dea.ga.gov.au/notebooks/Tools/).

* If you add a new dependency to [setup.py](https://github.com/GeoscienceAustralia/dea-notebooks/blob/stable/Tools/setup.py), you must also remember to add it to [mock_imports.txt](https://github.com/GeoscienceAustralia/dea-docs/blob/main/docs/mock_imports.txt) in the dea-docs repository. (It's inside the `docs` folder.) If you forget to do this, the relevant [library documentation](https://docs.dea.ga.gov.au/notebooks/Tools/) pages will disappear from the Knowledge Hub!

