## WP1

- [x] Define mapping between Neo and NIX objects.
- [x] Write prototype converter as a Neo IO that can write NIX files.
- [x] Write tests for the writer.
- [x] Update mappings.md accordingly when the writer is finished based on changes made to the mapping model during development.

## WP2

- [x] Write basic reader for NIX files that creates a Neo data structure.
    - The initial reader should assume that the NIX file was written by the IO and each object's `type` defines its original Neo type.
- [x] Write tests for the reader.
- [x] Implement lazy loading, lazy cascading, and no cascade read modes.
- [x] Write tests for lazy loading and lazy/no cascading.

## WP3
- [x] Implement partial writing for the writer. The writer should only overwrite NIX entities when the corresponding Neo objects were changed.
- [x] Write tests for partial writing.

## WP4
- [x] ~~Implement the IO without using the NIXPy bindings.~~ Uses pure Python NIXPy backend.

## General tasks
- [x] Pass common Neo IO tests which test for compliance.
- [x] Use BaseIO logger for errors and warnings.
- [ ] Documentation: usage, implementation internals, effect of lazy loading, lazy cascading, and no cascading.

## Future improvements
- [ ] Generalise the reader so that it makes no assumptions for the origin of the NIX objects and their values (see issue #35).
- [ ] Write *unrooted* data objects, without requiring a top-level Neo Block. For example, writing an AnalogSignal directly should create a generic NIX Block and Group and store the signal accordingly.

