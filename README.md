# dcat-shape-annotation-specification
Specification of how DCAT-AP descriptions of RDF datasets, distributions, and data services are annotated with SHACL shapes (via `dcterms:conformsTo`, `dcat:qualifiedRelation`, or `sh:shapesGraph`), and of the shape relationship roles (`disc-roles.ttl`) that qualify these annotations. It also specifies how clients discover the datasets and data services of annotated catalogs, using the query-shape subsumption algorithm of the [subsumption specification](https://github.com/DiSHACLed/subsumption-specification).

`20250422142901-describing_microservices.md` is an exploratory note on describing microservices with DCAT and SHACL; its final place is still to be decided.

Extracted, with the subsumption specification, from [discovery-specification](https://github.com/DiSHACLed/discovery-specification), which they replace; the commits that touched this content keep their history here, each with an `Extracted-from:` trailer naming its original commit.
