# Arction MVP verification

The 29 November 2026 Docker run passed all 46 tests with 92% statement coverage. The suite included the published AUTOSAR R24-11 schema check and independent DBC parsing. The shared Docker PR gate built the 20-element baseline twice from six fresh Git clones. Direct directory comparison found all six generated files byte-identical to the original baseline. The gate rejected the ADAS-only candidate with `COM-002` and accepted the coordinated ADAS and Body revisions. [Test log](pytest.log) · [JUnit](junit.xml) · [Coverage](coverage.xml) · [Local baseline record](release-candidate.json)

Hosted GitHub PR runs, required-check configuration, and maintainer release approval are pending. The baseline record identifies the exact toolchain and vehicle lock revisions tested locally. [GitHub setup](../../ee-arch-toolchain/docs/github-actions.md)

| Criterion | Local evidence |
| --- | --- |
| MVP-01 DSL and JSON Schema | The compiler accepts the fixture and rejects invalid YAML and schema violations. [DSL](../../ee-arch-schema/README.md) · [Integration tests](../../ee-arch-toolchain/tests/test_integration.py) |
| MVP-02 Typed IR | Tests check typed lookups and relationships. Two clean replays matched the canonical IR and all generated files. [IR](baseline/architecture.ir.json) · [Replay record](release-candidate.json) |
| MVP-03 Core entities | The fixture and IR contain ECUs, networks, components, services and signals. [IR](baseline/architecture.ir.json) |
| MVP-04 Cross-repository references | The Body consumer resolves to the ADAS provider. Missing and wrong-kind references fail. [IR](baseline/architecture.ir.json) · [Integration tests](../../ee-arch-toolchain/tests/test_integration.py) |
| MVP-05 Manifest and lockfile | Locked commits replay after refs move. Tests reject missing revisions, stale vehicle inputs and mismatched tool versions. [Lock](../vehicle.lock.json) · [Integration tests](../../ee-arch-toolchain/tests/test_integration.py) |
| MVP-06 Multi-repository build | Six fresh local clones replay the integrated vehicle from the checked-in lock. [Provenance](baseline/build.provenance.json) · [Replay record](release-candidate.json) |
| MVP-07 Semantic rules | The suite checks 13 distinct rule IDs against the valid fixture and synthetic faults. [Rule catalog](../../ee-arch-toolchain/docs/compiler.md) · [Integration tests](../../ee-arch-toolchain/tests/test_integration.py) |
| MVP-08 GitHub PR validation | The shared Docker gate rejected and accepted the expected revisions locally. Hosted runs and the required-check setting remain pending. [GitHub setup](../../ee-arch-toolchain/docs/github-actions.md) |
| MVP-09 Candidate revisions | The ADAS-only revision failed and the corrected exact ADAS and Body pair passed. [Rejection](incompatible-validation.json) · [Acceptance](corrected-validation.json) · [Candidate provenance](corrected-provenance.json) |
| MVP-10 Semantic diff | The candidate diff identifies changed properties and affected elements. A formatting-only fixture produces zero semantic changes. [Candidate diff](semantic-diff.json) · [Integration tests](../../ee-arch-toolchain/tests/test_integration.py) |
| MVP-11 DBC and ARXML | `cantools` parsed the DBC in strict mode. `lxml` checked mapped ARXML signals and validated against the published AUTOSAR R24-11 XSD. [Output profiles](baseline/artifact.profiles.json) · [DBC](baseline/platform__body_can.dbc) · [ARXML](baseline/vehicle.arxml) · [Tests](junit.xml) |
| MVP-12 Topology | The generated SVG carries both ECUs, both networks and all four physical connections from the IR. [Topology](baseline/topology.svg) · [Artifact tests](../../ee-arch-toolchain/tests/test_artifacts.py) |
| MVP-13 Demonstration and fault injection | The test reports and gate replay cover the local cases. The hosted PR evidence is still open. [Test log](pytest.log) · [JUnit](junit.xml) · [Local baseline record](release-candidate.json) |
