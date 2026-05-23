# Cityscrape

Cityscrape builds tools for collecting, correlating, and analyzing real estate and urban data. The platform combines source-specific scraping, geospatial processing, database automation, a Go backend, shared protobuf contracts, and a Flutter map-first application.

The current direction is to make correlation a shared framework rather than a one-off ETL layer: reusable foundations for associating listings, agencies, buildings, developments, locations, prices, and source records across multiple parsing and enrichment workflows.

## Repositories

| Repository | Role |
| --- | --- |
| [`scraping`](https://github.com/cityscrape/scraping) | Distributed Python scraping pipeline for real estate sources, built on Scrapy, Playwright, RabbitMQ, PostgreSQL, MongoDB, and Kubernetes-oriented deployment. |
| [`database`](https://github.com/cityscrape/database) | Database migrations, synchronization, generated runtime contracts, and operator automation for Cityscape data stores. |
| [`backend`](https://github.com/cityscrape/backend) | Go services exposing gRPC and HTTP APIs for search, locations, lots, pricing, projects, admin workflows, authentication, and telemetry. |
| [`proto`](https://github.com/cityscrape/proto) | Shared Protocol Buffer definitions for backend services and application clients. |
| [`app`](https://github.com/cityscrape/app) | Flutter application for map-centric project work, geospatial analysis, graph-based actor workflows, and synchronized project state. |
| [`geo`](https://github.com/cityscrape/geo) | Utilities and notebooks for geospatial data conversion and source map data preparation. |
| [`infra`](https://github.com/cityscrape/infra) | Infrastructure automation for cloud resources, Kubernetes bootstrap, platform services, observability, registry storage, and generated deployment contracts. |

## Platform Shape

Cityscrape is organized around a few durable boundaries:

- Source ingestion turns real estate websites and APIs into normalized, traceable source records.
- Database contracts keep infrastructure outputs, operator workflows, and runtime services aligned.
- Shared protobufs define the API surface used by backend services and clients.
- Backend services provide search, geospatial, pricing, project, and administrative capabilities.
- The Flutter app presents those capabilities through a map-centric, graph-aware workspace.
- Infrastructure and platform automation keep deployments reproducible across provisioning, cluster bootstrap, and in-cluster services.

## Development Notes

Most repositories use repository-local task entrypoints:

- Python automation repos use `doit`.
- Flutter and Go repos use `Taskfile.yml`.
- Infrastructure flows are contract-driven: Pulumi produces outputs, generated contracts stabilize those outputs, Ansible consumes them for cluster bootstrap, and platform Pulumi deploys in-cluster services.

When working in the scraping repository, spiders live under `sources/`, not under the base Scrapy project. Vendored code under `thirdparty/` is treated as custom fork code and should only be changed intentionally.

When working in the app repository, the architecture centers on actors, reactive properties and variables, a project graph, and command-based state mutation with undo/redo.
