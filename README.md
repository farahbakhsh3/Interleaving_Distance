# Interleaving Distance

An experimental Python implementation exploring interleaving distance for rooted trees represented by node coordinates and parent relationships.

> **Research prototype:** the current `Tree.interleaving_distance()` method is incomplete. It currently returns `True` after constructing augmented trees; this value must not be interpreted as a computed distance or a verified decision. The repository is not a production-ready implementation.

## Repository contents

- `Main.py` — tree construction, simplification, augmentation, and experimental matching helpers.
- `Main.ipynb` — notebook version of the experiment.
- `test.csv`, `test2.csv` — input tree data.
- `data1.swc`, `data2.swc` — additional SWC-format data files; the current script's entry point reads the CSV files.
- `tree*_root*.png` — generated tree visualizations (when Graphviz is available).
- `LICENSE` — GNU General Public License v3.0.

## Requirements

The Python script imports Python 3, `anytree`, `pandas`, and `tqdm`. Generating images with `DotExporter.to_picture()` also requires the Graphviz executable on `PATH`.

```bash
python -m pip install anytree pandas tqdm
```

No pinned dependency file or automated test suite is currently provided.

## Run the current experiment

Run from the repository root so relative input paths resolve:

```bash
python Main.py
```

The entry point reads `test.csv` and `test2.csv`, builds and simplifies two trees, attempts to export visualizations, and calls `tree1.interleaving_distance(tree2, 1)`. The numeric argument is the experiment's epsilon parameter. Graphviz export requires its system executable.

## Input format

The CSV reader expects columns `Node_No`, `X`, `Y`, and `Parent_No`. A parent value of `-1` marks the root. Rows must be ordered so each non-root node's parent has already been created. The implementation assumes a single root.

## Current limitations

- The interleaving-distance decision procedure is unfinished; `interleaving_distance()` currently returns a constant `True` after augmentation.
- The entry point is tied to the two sample CSV filenames.
- Input validation, reproducible automated tests, and dependency version constraints are not supplied.
- Treat the notebook and script as experimental research material. Do not use the returned boolean as a mathematical result until the algorithm and its tests are completed.

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
