This guide will give you some helpful advice for editing the [DEA Tools Python package](DeaTools) and its accompanying [API documentation](ApiDocumentation).

* If you add a new dependency to [setup.py](Setup), you must also remember to add it to [/docs/mock_imports.txt](MockImports) in the dea-docs repository. (It is located inside the `docs` folder.) If you forget to do this, the relevant [API documentation](ApiDocumentation) pages will disappear from the Knowledge Hub!

[DeaTools]: https://github.com/GeoscienceAustralia/dea-notebooks/tree/stable/Tools
[ApiDocumentation]: https://docs.dea.ga.gov.au/notebooks/Tools/
[Setup]: https://github.com/GeoscienceAustralia/dea-notebooks/blob/stable/Tools/setup.py
[MockImports]: https://github.com/GeoscienceAustralia/dea-docs/blob/main/docs/mock_imports.txt
