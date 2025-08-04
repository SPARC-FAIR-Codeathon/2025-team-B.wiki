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

### 🧬 Full Metadata, Always Included

Every SPARC FUSE export – whether `.zarr`, `.npz`, or `.mat` – **automatically bundles all SPARC metadata** available for the source file or dataset.

In addition, we append detailed **conversion-specific metadata**, including:

```python
meta = {
    "time_units": "seconds",
    "time_auto_generated": True,
    "source_format": "acq",
    "database_id": "1337",
    "sampling_frequency": 1000.0,
    "channel_names": ["CH1", "CH2", "CH3"],
    "channel_units": ["mV", "mV", "mV"],
    "version": "v1.0",
    "upload_date": "2025-07-15T12:34:56Z",
    "conversion_date": "2025-08-03T10:01:22Z",
    "auto_mapped": True,
    "doi": "10.12345/sparc.1337",
    "original_file_name": "20_1021.acq",
    "sparc_subject_id": "sub-ChAT-Male-Subject-1",
    "anatomical_location": "vagus nerve",
    "sweep_mode": False,
    "notes": "Mapped using SPARC FUSE"
}
```
> 💡 This metadata is embedded directly into .zarr attributes or stored as structure / dictionary in .mat / .npz files. Every export is fully self-describing and ready for downstream use or publication.

### 🧠 Smart Mapping with Confidence Scoring

**SPARC FUSE** uses a hybrid mapping system to extract standardized signals, time vectors, metadata, and annotations from a wide range of raw data formats:

- 🔧 Handcrafted descriptors: Expert-written mappings for known formats like .smr, .abf, .adicht, etc.
- 🤖 Heuristic auto-mapping: If no direct match is found, FUSE evaluates all known descriptors using a scoring system and applies the best match.
- 📊 Mapping score: Each descriptor is scored based on required fields (like signals, time, sampling_frequency). The descriptor with the highest score is selected.

# Scoring and fallback logic
```python
result = evaluate_mapping_fields(descriptor, context)
score = score_mapping_result(result, descriptor)
```

>💡 The selected descriptor is recorded in the output metadata, along with auto_mapped = true if it was selected heuristically. This gives you full transparency into how the conversion was performed.

If time is missing in the original file, FUSE will auto-generate a time vector from signal length and set:

```python
"time_auto_generated": true
```

This mapping system ensures that even unknown or partially supported formats can be converted with best-effort accuracy — and that you always know how the output was produced.

---
