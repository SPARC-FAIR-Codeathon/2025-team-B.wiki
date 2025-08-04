<img src="https://github.com/SPARC-FAIR-Codeathon/2025-team-B/blob/main/assets/logo.png" width="1000"/>

## What is SPARC FUSE?

SPARC FUSE is a file unification and standardization engine for SPARC datasets.

Whether you’re on the command line, in a Python notebook, or on the SPARC Portal itself, FUSE converts the **40+ eclectic imaging & time-series formats** scattered across SPARC datasets into **one clean, cloud-native Zarr layout** (or `.mat` / `.npz`, if you prefer).

✅ **Out of the box, SPARC FUSE supports over 82% of all imaging and time-series file types** found in public SPARC datasets.

* **CLI / Python API** – one call turns raw files into analysis-ready arrays that slot straight into Xarray + Dask, MATLAB, PyTorch, etc.  
* **Browser extension** – adds a “Convert & Download” button to every dataset page so you can grab ready-to-analyze Zarr bundles without leaving your browser.  
* **Cloud-first** – outputs stream directly from S3 for zero-copy workflows that scale from your laptop to HPC or Lambda.

Spend your time on science, not on hunting converters and understanding proprietary internal file structures. 🦾

## Documentation

# Contents:

* [Documentation](api.md)
  * [[api]]
  * [`download_and_convert_sparc_data()`](api.md#sparc_fuse_core.download_and_convert_sparc_data)
  * [`download_and_move_sparc_file()`](api.md#sparc_fuse_core.download_and_move_sparc_file)
  * [`fetch_dataset_metadata()`](api.md#sparc_fuse_core.fetch_dataset_metadata)
  * [`get_sparc_datasets_by_id()`](api.md#sparc_fuse_core.get_sparc_datasets_by_id)
  * [`list_primary_files()`](api.md#sparc_fuse_core.list_primary_files)
  * [`list_sparc_datasets()`](api.md#sparc_fuse_core.list_sparc_datasets)
  * [`print_project_metadata()`](api.md#sparc_fuse_core.print_project_metadata)
