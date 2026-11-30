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

Check out the `v0.2.0` toolchain release and fetch the `v0.2.0` vehicle baseline and the `v1.0.0` tag from each model repository. From the directory containing the six repositories, run the following commands.

```bash
export ARCTION_TOOLCHAIN_VERSION=v0.2.0
BUILDX_NO_DEFAULT_ATTESTATIONS=1 docker compose -f ee-arch-toolchain/compose.yaml build arction
docker compose -f ee-arch-toolchain/compose.yaml run --rm arction build --locked --vehicle-version v0.2.0 \
  --out ee-arch-vehicel-model1/build/baseline
docker compose -f ee-arch-toolchain/compose.yaml run --rm --entrypoint python arction \
  -m pytest /opt/arction/tests -p no:cacheprovider --cov=arction --cov-report=term-missing
```

The output includes `architecture.ir.json`, topology, sample DBC and ARXML artifacts, and `build.provenance.json` with selected release tags and tool versions. Use a toolchain whose version labels match the vehicle lock and a new or empty output directory for each run. Compose defaults to UID and GID 1000. Set `ARCTION_UID` and `ARCTION_GID` if your workspace uses different ownership.

## Prepare or migrate a baseline

Use `--worktree` on `validate` to preview local model edits. To prepare a new release, select the exact `version` tag for each model package in the `arction/v2` manifest, then commit the manifest and vehicle model updates. Run `arction lock` through Compose and commit the resulting `arction/lock/v2` lockfile. Review the build and publish a new vehicle `v<major>.<minor>.<hotfix>` tag on the commit containing the manifest, models and lockfile. Hosted CI selects a baseline through `ARCTION_VEHICLE_VERSION`, which defaults to `v0.2.0`.

When migrating the historical `v0.1.0` baseline, change the manifest format to `arction/v2`, replace each package's `ref` field with `version: v1.0.0`, and regenerate the lock with toolchain `v0.2.0`. Leave the historical tags in place. Replaying the v1 lockfile also requires the original Git history recorded in that file.

## Review a change across repositories

The `v2.0.0` tags in the ADAS and Body repositories contain a version 2 provider and a consumer that requires version 2. The following example runs from the workspace root. Allow the first `validate` command to fail with `COM-002`, then build the coordinated candidate.

```bash
docker compose -f ee-arch-toolchain/compose.yaml run --rm arction validate \
  --vehicle-version v0.2.0 --candidate adas=v2.0.0

docker compose -f ee-arch-toolchain/compose.yaml run --rm arction build --locked \
  --vehicle-version v0.2.0 --candidate-set ee-arch-vehicel-model1/changesets/corrected.json \
  --out ee-arch-vehicel-model1/build/corrected

docker compose -f ee-arch-toolchain/compose.yaml run --rm arction diff \
  ee-arch-vehicel-model1/build/baseline/architecture.ir.json \
  ee-arch-vehicel-model1/build/corrected/architecture.ir.json
```

See the [local MVP evidence](evidence/README.md), [GitHub Actions setup](../ee-arch-toolchain/docs/github-actions.md), and [artifact profiles and verification](../ee-arch-toolchain/docs/artifact-profiles.md).
