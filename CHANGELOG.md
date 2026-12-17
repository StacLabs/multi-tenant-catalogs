# Changelog

All notable changes to the "Multi-Tenant Catalogs" STAC API Extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v1.1.0] - 2026/12/17

### Added
- **Scoped Collection Search Binding and `multi-tenant-catalogs#collection-search` Conformance Class:** `GET /catalogs/{catalogId}/collections` now binds the [STAC API Collection Search](https://github.com/stac-api-extensions/collection-search) extension to the scoped listing. When the API advertises the new optional `https://api.stacspec.org/v1.1.0/multi-tenant-catalogs#collection-search` marker class, the Collection Search conformance classes it advertises apply to the scoped endpoint (`collection-search`: `bbox`/`datetime`; `#free-text`: `q`; `#filter`: `filter`/`filter-lang`/`filter-crs`; `#sort`: `sortby`; `#fields`: `fields`), matched on the conformance class regardless of its version segment. `limit` and `token` are pagination primitives accepted regardless of the marker; other parameters received while their group is unbound SHOULD return 400. Because parameter groups bind through the upstream conformance classes, this presumes the API also serves `GET /collections` under Collection Search; advertising only the marker class binds no parameters. All constraints are ANDed onto the catalog scope and MUST NOT expose resources outside `{catalogId}`. The binding applies to `GET` only — `POST` remains reserved for the Transaction extension. Documented in a new "Scoped Collection Listing" section and in `openapi.yaml`, including the optional scoped collection queryables and sortables endpoints — `GET /catalogs/{catalogId}/collection-queryables` and `GET /catalogs/{catalogId}/collection-sortables` are the recommended paths (the queryables/sortables links are authoritative and paths are implementation-chosen), required when `#filter` or `#sortables` are bound, respectively.

- **Scoped Aggregation Binding and `multi-tenant-catalogs#aggregation` Conformance Class:** Added the optional `https://api.stacspec.org/v1.1.0/multi-tenant-catalogs#aggregation` marker class and the catalog-scoped `GET /catalogs/{catalogId}/aggregations`, `GET /catalogs/{catalogId}/aggregate`, and `POST /catalogs/{catalogId}/aggregate` endpoints. They reuse the [STAC API Aggregation](https://github.com/stac-api-extensions/aggregation) extension's parameters, operations, and response formats, and require the upstream `https://api.stacspec.org/v0.3.0/aggregation` class. Aggregations cover the same Item set as Scoped Search, with each Collection and Item counted once. Documented in a new "Scoped Aggregation" section, the Sub-Catalog link relations, and `openapi.yaml`.

### Changed
- **Conformance Class Versioning:** `openapi.yaml` `info.version` is now `1.1.0`. The new marker classes (`multi-tenant-catalogs#collection-search`, `multi-tenant-catalogs#aggregation`) are minted at `v1.1.0` URIs, while classes defined in `v1.0.0` (`multi-tenant-catalogs`, `/search`, `/transaction`) keep their `v1.0.0` URIs. The extension's own classes are matched on the class name regardless of the version segment, so later releases do not invalidate earlier advertisements.
- **Core Collection Updates:** Reworded the note in Scoped Collection Update (Section 2.1). Implementations SHOULD now keep a collection's `parent_ids` when it is updated through the core `PUT /collections/{collectionId}` route. The previous note told clients to update collections only through the scoped route because the core route could lose the hierarchy; clients still SHOULD do so where an implementation doesn't preserve `parent_ids`.
- **Scoped Collection Extension Links:** `GET /catalogs/{catalogId}/collections/{collectionId}` SHOULD now include the links that implemented extensions (such as Filter, Sort and Aggregation) define on `/collections/{collectionId}`, with the same `rel`. The `href` MAY point to the global endpoint or to a scoped equivalent.
- **Scoped Extension Paths:** A scoped equivalent of a global extension endpoint MAY use the global path below `/catalogs/{catalogId}`, for example `/catalogs/{catalogId}/collections/{collectionId}/sortables`. Only the queryables paths are reserved.
- **Sub-Catalog Conformance:** Added a section on what `GET /catalogs/{catalogId}/conformance` lists: it SHOULD list the classes the scoped endpoints implement and SHOULD NOT list classes that only the global endpoints implement. A `conformsTo` array on `/catalogs/{catalogId}` MUST list the same classes. The Filter Extension & Queryables rule now checks this endpoint instead of the Sub-Catalog Landing Page.

### Fixed
- **Scoped Search Responses:** Documented the `403 Forbidden` response on `GET` and `POST /catalogs/{catalogId}/search` in `openapi.yaml` for implementations that reject, rather than ignore, requested `collections` outside the catalog's descendant tree, as the README already permits. Named the status code in the README.
- **Link-by-Reference Responses:** Documented the `404 Not Found` response on `POST /catalogs/{catalogId}/catalogs` and `POST /catalogs/{catalogId}/collections` in `openapi.yaml` for an id-only payload whose `id` does not exist, which the README already requires.
- **Scoped Collection Queryables:** The README now reserves `/catalogs/{catalogId}/collections/{collectionId}/queryables`, which `openapi.yaml` already defines, and lists it in the Discovery table. Both queryables paths remain OPTIONAL, and their Discovery rows now say they are exposed only when `/catalogs/{catalogId}/conformance` lists the Filter class.
- **Filter Conformance URI:** Replaced `https://api.stacspec.org/v1.0.0/filter`, which the Filter Extension does not define, with `http://www.opengis.net/spec/ogcapi-features-3/1.0/conf/filter`.

## [v1.0.0] - 2026-09-17

### Changed
- **Stable Release:** Promoted the extension from release candidate to stable and updated all associated conformance class URIs from `v1.0.0-rc.2` to `v1.0.0` (`multi-tenant-catalogs`, `multi-tenant-catalogs/search`, `multi-tenant-catalogs/transaction`).
- **Children Extension v1.0.0:** Upgraded the STAC API - Children dependency from `v1.0.0-rc.2` to `v1.0.0`. The recommended conformance class URI is now `https://api.stacspec.org/v1.0.0/children`, and the `?type` query parameter on `GET /catalogs/{catalogId}/children` is now governed by the optional `https://api.stacspec.org/v1.0.0/children#type-filter` conformance class. Aligned with v1.0.0 requirements: `**/children` responses MUST include `root`, `parent`, and `self` links; each entity in `children` MUST be a valid Catalog or Collection and include a `self` link; and Catalogs containing `child` links MUST expose a `rel="children"` link when the implementation advertises the Children conformance class.

## [v1.0.0-rc.2] - 2026-06-15

### Added
- **Scoped Search Endpoints:** Introduced `GET /catalogs/{catalogId}/search` and `POST /catalogs/{catalogId}/search` to allow STAC item searches strictly bounded to a catalog's descendant tree. Included a new optional `https://api.stacspec.org/v1.0.0-rc.2/multi-tenant-catalogs/search` conformance class for APIs to explicitly advertise this capability.

### Changed
- **Release Candidate 2:** Bumped the extension version and updated all associated conformance class URIs from `v1.0.0-beta.4` to `v1.0.0-rc.2` to reflect the progression toward a stable release.

## [v1.0.0-rc.1] - 2026-05-20

### Added
- **Scoped Collection Update (`PUT`)**: Added `PUT /catalogs/{catalogId}/collections/{collectionId}` endpoint to update collection metadata within a scoped catalog context. This operation preserves existing hierarchy links (parent_ids) unless explicitly modified.
- **DAG Preservation Guidance**: Added documentation note recommending that updates to collections be performed through scoped routes rather than core STAC routes to properly preserve the poly-hierarchy DAG structure.

## [v1.0.0-beta.4] - 2026-03-13

### Added
- **Poly-Hierarchy via `rel="related"`**: Implemented `rel="related"` links to expose alternative parents for collections and catalogs belonging to multiple catalogs simultaneously, preserving Directed Acyclic Graph (DAG) traversal for advanced clients.
- **Canonical and Duplicate Links:** Added `rel="canonical"` to identify the primary global endpoint (e.g., `/collections/{id}`) for resources accessed via scoped catalog routes. Added `rel="duplicate"` to expose alternative scoped URIs where the identical resource can be accessed, aiding client-side deduplication.
- **Bidirectional Duplicate Links:** Clarified that global `/collections/{collectionId}` endpoints MAY also include `rel="duplicate"` links to their scoped `/catalogs/{catalogId}/collections/{collectionId}` counterparts.

### Changed
- **Strict Single `rel="parent"` Linking**: Updated dynamic link generation across all endpoints to strictly enforce a single, contextual `rel="parent"` link based on the request route. This helps ensure backward compatibility with UI clients (like STAC Browser) and protects breadcrumb navigation.
- **Documentation & OpenAPI**: Updated the extension specification and OpenAPI definitions to formally document the "One Parent, Multiple Related" poly-hierarchy consensus.
- **Security Warning**: Changed security note about `rel="duplicate"` links from NOTE to WARNING to better highlight the importance of the security consideration.

## [v1.0.0-beta.3] - 2026-03-05

### Added
- **Optional Transactions Conformance Class:** Explicitly separated the management plane (`POST`, `PUT`, `DELETE`) into an optional `https://api.stacspec.org/v1.0.0-beta.2/multi-tenant-catalogs/transaction` conformance class. This ensures public-facing APIs can safely implement the core extension as read-only by default without violating the specification.

### Changed
- **STAC Browser Compatibility:** Updated Link Relations section to explicitly support poly-hierarchy with multiple `rel="parent"` links for catalogs with multiple parents. Clarified that top-level sub-catalogs without other parents MUST point to the Global Root.
- **Dynamic Linking Specification:** Enhanced the "Safety-First Architecture" note to provide explicit implementation guidance: maintain a backend mapping of `parent_ids` and dynamically generate `rel="parent"` and `rel="child"` HATEOAS links at runtime, rather than persisting static link objects in the database.
- **Example JSON Response:** Updated the Registry List example to demonstrate nested catalog structure with proper parent-child relationships, showing what STAC Browser and other clients should expect when traversing true Directed Acyclic Graphs (DAGs).

## [v1.0.0-beta.2] - 2026-03-02

### Changed
- **Linking Logic:** Updated `POST /catalogs/{id}/collections` to support a **"Link by Reference"** payload (ID only). This allows clients to link existing collections to new catalogs without re-uploading the full metadata body.
- **Deletion Safety:** Explicitly defined `DELETE` operations on `/catalogs/...` endpoints as **"Unlink"** actions. Added normative language guaranteeing that these endpoints must never delete the underlying Collection or Item data from the database.
- **Linking Logic:** Updated `POST /catalogs/{id}/catalogs` to support the same "Link by Reference" pattern for sub-catalogs.

## [v1.0.0-beta.1] - 2026-01-11

### Added
- **Recursive Hierarchy:** Defined the `/catalogs/{id}/catalogs` endpoint to support infinite nesting of sub-catalogs.
- **Poly-Hierarchy:** Explicitly defined support for Collections belonging to multiple Catalogs simultaneously.
- **Transactional API:** Added `POST`, `PUT`, and `DELETE` endpoints for managing the catalog structure.
- **Safety Logic:** Defined "Adoption" rules where orphaned resources are automatically moved to the Root Catalog to prevent data loss.

### Fixed
- Updated Conformance Class URIs to match the new versioning.

[Unreleased]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.1.0...main
[v1.1.0]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.0.0...v1.1.0
[v1.0.0]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.0.0-rc.2...v1.0.0
[v1.0.0-rc.2]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.0.0-rc.1...v1.0.0-rc.2
[v1.0.0-rc.1]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.0.0-beta.4...v1.0.0-rc.1
[v1.0.0-beta.4]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.0.0-beta.3...v1.0.0-beta.4
[v1.0.0-beta.3]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.0.0-beta.2...v1.0.0-beta.3
[v1.0.0-beta.2]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/compare/v1.0.0-beta.1...v1.0.0-beta.2
[v1.0.0-beta.1]: https://github.com/Healy-Hyperspatial/multi-tenant-catalogs/releases/tag/v1.0.0-beta.1
