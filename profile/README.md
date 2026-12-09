  # mloda.ai                                                                                                                                                                                                                  
                                                                                                                                                                                                                           
  **Open Data Access for AI and ML**                                                                                                                                                                                       
                                      
  mloda is an open-source data access layer that connects AI tools to data sources reliably. Describe what data you need - mloda delivers it.

  ## Repositories

  | Repository | Description |
  |------------|-------------|
  | [**mloda**](https://github.com/mloda-ai/mloda) | Core Python library. Plugin-based, traceable, framework-agnostic data access for AI agents and ML pipelines. |
  | [**mloda-registry**](https://github.com/mloda-ai/mloda-registry) | Community and enterprise plugins, registry tooling, and development guides. |
  | [**mloda-plugin-template**](https://github.com/mloda-ai/mloda-plugin-template) | Template for creating your own FeatureGroups, ComputeFrameworks, and Extenders. |

  ## Quick Start

  Requires Python 3.11 to 3.14.

  ```bash
  pip install mloda

  from mloda.user import PluginLoader, mloda
  PluginLoader.all()

  result = mloda.run_all(
      features=["customer_id", "income", "income__sum_aggr", "age__avg_aggr"],
      compute_frameworks=["PandasDataFrame"],
      api_data={"SampleData": {
          "customer_id": ["C001", "C002", "C003", "C004", "C005"],
          "age": [25, 35, 45, 30, 50],
          "income": [50000, 75000, 90000, 60000, 85000]
      }}
  )
```

  Why mloda?

  - Declarative - AI agents describe data needs, mloda resolves execution
  - Plugin-based - Compose transformations without orchestration code
  - Traceable - the open-source core maps each requested feature to its configured source columns (`mloda explain`, no run needed); the open-source mloda-community-openlineage extender records runs as OpenLineage events; the source-available mloda-enterprise adds column lineage and masking facets
  - Framework-agnostic - Works with Pandas, Polars, Spark, and custom backends
  - Private - Runs on your infrastructure, no data leaves your systems

  Project status (as of December 2026)

  - Open source (Apache-2.0) since January 2025, with more than 60 releases, about 40 of them in the past year
  - Maintained by Tom Kaltofen (@TomKaltofen, also @TKaltofen), with contributions from more than 50 outside contributors
  - Details and contact: https://github.com/mloda-ai/mloda#project-status-and-maintainers

  Get Involved

  - Browse community plugins in the https://github.com/mloda-ai/mloda-registry
  - Create your own plugin using the https://github.com/mloda-ai/mloda-plugin-template
  - Read the https://mloda.ai
