# mi

`mi` is the Mizuumi command-line tool for publishing bundles and running Spark and Daft jobs and Argo workflows.

## Install on Apple Silicon

Install `mi 0.1.2` from a native arm64 terminal on a Mac with an Apple M-series chip. This release supports the version 2 workflow files below.

```sh
curl -fsSL https://github.com/mizuumilabs/cli/releases/download/v0.1.2/install.sh | sh
```

If your shell needs a PATH update, the installer prints the command to run and the startup file to save it in. Run `mi --version` and confirm it prints `mi 0.1.2`. The installer verifies the archive's SHA-256 checksum and installs into `~/.local/bin`. To install manually, download the archive and checksum from the [v0.1.2 release](https://github.com/mizuumilabs/cli/releases/tag/v0.1.2).

Run `mi --help` to see the available commands.

## Configure dev access

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and sign in with a Mizuumi account that can deploy bundles and run workflows in your tenant.

```sh
mi auth login --profile personal --env dev
mi bundle configure --profile dev --auth personal
```

Complete sign-in in your browser. Select `personal` when asked which account to link to the `dev` profile.

Each example creates a separate project. Start in a parent directory where you can create folders. In each `mizuumi.yaml`, replace `hdbank` with your tenant ID and `demo-runner` with the service account client ID you can run jobs as. Your personal account submits the workflow. The service account runs its tasks.

## Run a Spark job with Argo Workflows

Create a project and keep the generated `main.py`, `pyproject.toml` and `uv.lock`. The sample Spark job adds 42 to each of two numbers and checks the result.

```sh
mi bundle init --name spark-demo --directory spark-demo
cd spark-demo
```

Replace `mizuumi.yaml` with the following configuration. The `spark-check` workflow runs the `main` job as a single Argo task.

```yaml
version: 2
bundle:
  name: spark-demo
jobs:
  main:
    engine: spark
    entrypoint: main.py
workflows:
  spark-check:
    tasks:
      - job: main
targets:
  dev:
    default: true
    profile: dev
    tenant: hdbank
    run_as: demo-runner
```

Validate the project locally, publish a revision, preview the submission and then run it.

```sh
mi bundle validate
mi bundle deploy
mi bundle run --workflow spark-check --dry-run
mi bundle run --workflow spark-check --wait
```

The Spark driver should print `MI_ARTIFACT_BUNDLE_OK: [42, 43]`. Use `--workflow spark-check` to submit through Argo. Running `mi bundle run main` submits the Spark job directly.

## Run point-in-time correct Feast joins with Argo Workflows

For each prediction, Feast selects the latest balance for that customer at or before the prediction time, within a one-day lookback. Customer 7 has a balance of 100 at 10:00 UTC and 250 at noon. The 11:00 prediction must still see 100.

This example runs a single Python task with a temporary Feast registry and Parquet file. It needs no shared Feast server and discards the data after the run. For deployment, start Docker with Buildx available to package dependencies for Linux AMD64 workers.

```sh
mi bundle init --name feast-demo --directory feast-demo
cd feast-demo
mkdir -p feast_demo
touch feast_demo/__init__.py
```

Replace `pyproject.toml` to build the local package and include Feast and its dependencies.

```toml
[project]
name = "feast-demo"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = ["feast==0.66.0", "pandas>=2.1,<3", "pyarrow"]

[build-system]
requires = ["hatchling==1.27.0"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["feast_demo"]
```

Replace `main.py` with the join and its result check.

```python
from datetime import timedelta
from tempfile import TemporaryDirectory

import pandas as pd
from feast import Entity, FeatureStore, FeatureView, Field, FileSource, RepoConfig
from feast.types import Int64
from feast.value_type import ValueType


def times(hours):
    return pd.to_datetime([f"2026-01-01 {h}:00" for h in hours], utc=True)


with TemporaryDirectory() as directory:
    path = f"{directory}/balances.parquet"
    pd.DataFrame({
        "customer_id": [7, 7],
        "event_timestamp": times([10, 12]),
        "balance": [100, 250],
    }).to_parquet(path, index=False)

    store = FeatureStore(config=RepoConfig.model_validate({
        "project": "join_demo",
        "provider": "local",
        "registry": f"{directory}/registry.db",
        "offline_store": {"type": "file"},
        "online_store": None,
    }))
    customer = Entity(name="customer", join_keys=["customer_id"], value_type=ValueType.INT64)
    view = FeatureView(
        name="balances",
        entities=[customer],
        ttl=timedelta(days=1),
        schema=[Field(name="balance", dtype=Int64)],
        source=FileSource(path=path, timestamp_field="event_timestamp"),
        online=False,
    )
    store.apply([customer, view])

    predictions = pd.DataFrame({
        "customer_id": [7, 7],
        "event_timestamp": times([11, 13]),
    })
    result = store.get_historical_features(
        entity_df=predictions, features=["balances:balance"]
    ).to_df().sort_values("event_timestamp")
    print(result.to_string(index=False))
    if result["balance"].tolist() != [100, 250]:
        raise ValueError("Unexpected historical balances")
```

Replace `mizuumi.yaml` to enable wheel packaging for the Python job and expose it as the `historical-join` workflow.

```yaml
version: 2
bundle:
  name: feast-demo
jobs:
  join-balances:
    engine: python
    entrypoint: main.py
    python:
      wheel:
        platform: linux/amd64
workflows:
  historical-join:
    tasks:
      - job: join-balances
targets:
  dev:
    default: true
    profile: dev
    tenant: hdbank
    run_as: demo-runner
```

Refresh the dependency lock, test the join locally and validate the workflow.

```sh
uv lock
uv run main.py
mi bundle validate
```

The local run and the Argo task should both print these rows. The task fails if the balances differ.

```text
 customer_id           event_timestamp  balance
           7 2026-01-01 11:00:00+00:00      100
           7 2026-01-01 13:00:00+00:00      250
```

Publish and run the workflow from the same directory.

```sh
mi bundle deploy
mi bundle run --workflow historical-join --dry-run
mi bundle run --workflow historical-join --wait
```

## Check a workflow run

For either project, `deploy` publishes an immutable revision. The subsequent `run` uses the last successful deployment on this workstation. Deploy again after editing files, or pass `--release <revision-uuid>` to select a specific revision from `mi bundle revisions`.

`--dry-run` prints the submission request without starting a workflow. `--wait` waits for completion and exits nonzero on failure. To check again, run `mi bundle status <run-name>` from the project directory using the run name returned at submission.
