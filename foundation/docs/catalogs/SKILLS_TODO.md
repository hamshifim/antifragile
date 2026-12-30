# Skills maintenance TODO

- [ ] Inventory Markdown links, paths in backticks, anchors and implicit references across skill catalogs and skills. Choose one relative Markdown convention for explicit links and define which relationships express prerequisites versus related reading.
- [ ] If navigation warrants it, derive a graph deterministically from tracked Markdown. Normalize repository-relative paths, sort nodes and edges, verify anchors and flag dangling links. Keep source links authoritative. Allow cycles in related reading. Do not infer mandatory dependencies from ordinary links.
- [ ] Add a reusable pipeline steps section to Wielder App Form alongside Data Pipeline Form. Cover standalone versus parent invocation, typed inputs and outputs, explicit dependencies, planning, retries, verified checkpoint reuse, selective invalidation and run provenance. Cross-link DAG validation. Consider a separate skill only if multiple independent apps need more detail.
