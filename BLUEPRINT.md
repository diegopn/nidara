# Technical Blueprint

## Purpose and scope
Nidara is a static research-discovery application for exploring publication, author, and dataset records from public scholarly catalogs. Source metadata can be partial; completeness is not a measure of scientific quality.

## Application structure
- index.html provides the Portuguese base page and interface structure.
- js/app.js starts the interface and coordinates searches.
- js/core/ contains reusable search, normalization, filtering, sorting, URL, translation, saved-record, and export logic.
- js/providers/ contains external catalog requests and response normalization.
- css/ and assets/ provide shared presentation and static resources.
- scripts/build_site.py builds localized routes into dist/.
- tests/ contains Python and JavaScript checks.
- .github/workflows/ contains publishing automation.

## Data flow and boundaries
Search providers return public metadata that the core normalizes before filtering and display. Records are deduplicated by DOI when possible. Saved records remain in browser storage; exports are generated from selected records. Licenses, access links, and related records are displayed only when supplied by a source.

## Localization and delivery
Brazilian Portuguese is the base route; English and Spanish routes share the same interface keys and search behavior. Build output is generated from source files and should not be edited directly.
