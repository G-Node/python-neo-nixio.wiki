## WP1

- [x] Define mapping between Neo and NIX objects.
- [x] Write prototype converter as a Neo IO that can write NIX files.
- [x] Write tests for the writer.
- [ ] Update mappings.md accordingly when the writer is finished based on changes made to the mapping model during development.

## WP2

- [x] Write basic reader for NIX files that creates a Neo data structure.
    - The initial reader should assume that the NIX file was written by the IO and each object's `type` defines its original Neo type.
- [x] Write tests for the reader.
- [ ] Generalise the reader so that it makes no assumptions for the origin of the NIX objects and their values (see issue #35).
