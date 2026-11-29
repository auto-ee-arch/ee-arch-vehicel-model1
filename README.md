# Arction vehicle integration

The synthetic zonal vehicle exercises a Body component that consumes an independently versioned ADAS motion-status service. The integrated model covers Ethernet and CAN connectivity, deployment, requirement traceability and static engineering artifacts.

## Repository layout

Keep these six Git repositories as siblings in one workspace.

| Repository | Source authority |
| --- | --- |
| `ee-arch-schema` | [DSL, JSON Schema and shared types](../ee-arch-schema/README.md) |
| `ee-arch-toolchain` | [Compiler, resolver, CLI, generators and CI](../ee-arch-toolchain/README.md) |
| `ee-arch-platform` | [ECUs, networks and capacity](../ee-arch-platform/README.md) |
| `ee-arch-domain-body` | [Body component and service contract](../ee-arch-domain-body/README.md) |
| `ee-arch-domain-adas` | [ADAS status provider and contract](../ee-arch-domain-adas/README.md) |
| `ee-arch-vehicel-model1` | Requirements, deployments, communication bindings, synthetic CAN data and vehicle integration |

## Build and test with Docker

Check out the `v0.1.0` vehicle baseline and `v0.1.0` toolchain release tags in their respective repositories. Retain the `arction-model-v1.0.0` tags in each model repository so the source revisions are available to fresh checkouts. From the directory containing the six repositories, run the following commands.

```bash
export ARCTION_TOOLCHAIN_VERSION=v0.1.0
BUILDX_NO_DEFAULT_ATTESTATIONS=1 docker compose -f ee-arch-toolchain/compose.yaml build arction
docker compose -f ee-arch-toolchain/compose.yaml run --rm arction build --locked \
  --out ee-arch-vehicel-model1/build/baseline
docker compose -f ee-arch-toolchain/compose.yaml run --rm --entrypoint python arction \
  -m pytest /opt/arction/tests -p no:cacheprovider --cov=arction --cov-report=term-missing
```

The output includes `architecture.ir.json`, topology, sample DBC and ARXML artifacts, and `build.provenance.json` with selected revisions, toolchain versions and the declared release tag. Use a toolchain whose version labels match the vehicle lock and a new or empty output directory for each run. Compose defaults to UID and GID 1000. Set `ARCTION_UID` and `ARCTION_GID` if your workspace uses different ownership.

Use `--worktree` on `validate` to preview local model edits. To prepare a new locked baseline, commit the vehicle manifest and any vehicle source edits first. Update package refs in the manifest when selecting revised packages, then run `arction lock` through Compose and commit the resulting `vehicle.lock.json`. Release tags use the exact `v<major>.<minor>.<hotfix>` format and point to the approved vehicle commit containing the lock. Hosted CI selects that baseline with `ARCTION_VEHICLE_VERSION`, which defaults to `v0.1.0`.

## Review a change across repositories

The `arction-candidate-v2` branches contain a version 2 ADAS provider and a Body consumer that requires version 2. The following example runs from the workspace root. Allow the first `validate` command to fail with `COM-002`, then build the coordinated candidate.

```bash
adas_revision="$(git -C ee-arch-domain-adas rev-parse arction-candidate-v2)"
body_revision="$(git -C ee-arch-domain-body rev-parse arction-candidate-v2)"
vehicle_revision="$(git -C ee-arch-vehicel-model1 rev-parse --verify 'refs/tags/v0.1.0^{commit}')"

docker compose -f ee-arch-toolchain/compose.yaml run --rm arction validate \
  --vehicle-revision "$vehicle_revision" --candidate "adas=$adas_revision"

docker compose -f ee-arch-toolchain/compose.yaml run --rm arction build --locked \
  --vehicle-revision "$vehicle_revision" \
  --candidate "adas=$adas_revision" --candidate "body=$body_revision" \
  --out ee-arch-vehicel-model1/build/corrected

docker compose -f ee-arch-toolchain/compose.yaml run --rm arction diff \
  ee-arch-vehicel-model1/build/baseline/architecture.ir.json \
  ee-arch-vehicel-model1/build/corrected/architecture.ir.json
```

See the [local MVP evidence](evidence/README.md), [GitHub Actions setup](../ee-arch-toolchain/docs/github-actions.md), and [artifact profiles and verification](../ee-arch-toolchain/docs/artifact-profiles.md).
