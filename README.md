# infra-geocv

Python environment for geospatial computer vision. It uses `pystac-client` for
STAC searches and `odc-stac` to load imagery into xarray.

Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then
run from the repository root:

```sh
uv sync --locked
uv pip check --python .venv/bin/python
```

`uv` creates `.venv` with CPython 3.11.15 and installs the versions pinned in
`uv.lock`. Use `uv run --locked python` to work without activating the environment.

Check all eleven imports without fetching datasets or model weights:

```sh
uv run --locked python - <<'PY'
import geopandas, mlflow, odc.stac, pystac_client, rasterio, sahi
import segmentation_models_pytorch, torch, torchgeo, ultralytics, xarray

print("Imports OK. PyTorch:", torch.__version__)
PY
```

Keep imagery in `data/`, weights in `weights/`, and generated results in
`outputs/`. These directories and local MLflow runs are ignored by Git.
