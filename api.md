# 📘 API Reference
## sparc_fuse_core
### sparc_fuse_core.convert_imaging_file(local_path, \*, output_dir, ome_zarr_version=None, method='dask_image_gaussian', output_scale='3')

Convert *local_path* to an OME-Zarr store and return its Path.
:rtype: `Path`

* RGB images (.jpg/.png/…) are re-packed to channel-first OME-TIFF.
* ND2 is converted with nd2reader.
* LIF + a long list of bio-formats-compatible slide formats go through
  bfconvert.
* Plain TIFFs are sent directly to ngff-zarr.
* Everything else is attempted “as is” (ngff-zarr can open many types).

### sparc_fuse_core.download_and_convert_sparc_data(dataset_id, primary_paths=None, \*, output_dir='./output', descriptors_dir='./mapping_schemes', file_format='npz', overwrite=False)

Download → convert → clean-up pipeline.

Imaging files are routed through convert_imaging_file;
everything else goes through the descriptor-based mapper.
Raw downloads are stored only in a TemporaryDirectory and are
deleted as soon as conversion finishes.

### sparc_fuse_core.download_and_move_sparc_file(rel_path, dataset_id, output_dir)

Downloads a file from a SPARC dataset using the provided relative path and dataset ID,
then moves the downloaded file to the specified output directory.

The function ensures the relative path starts with ‘primary/’, constructs the appropriate
query path for the SPARC API, and handles file download and movement. If the file is not
found or an error occurs during download or movement, an error message is printed.

* **Parameters:**
  * **rel_path** (*str*) – The relative path to the file within the SPARC dataset.
  * **dataset_id** (*str*) – The identifier of the SPARC dataset to download from.
  * **output_dir** (*str*) – The directory where the downloaded file should be moved.
* **Raises:**
  * **FileNotFoundError** – If no matching file is found in the SPARC dataset.
  * **Exception** – For any other errors encountered during download or file movement.

## utils

### sparc_fuse_core.fetch_dataset_metadata(dataset_id)

Fetches metadata for a specified dataset from the Pennsieve Discover API.

* **Parameters:**
  **dataset_id** (*str* *or* *int*) – The unique identifier of the dataset to fetch metadata for.
* **Returns:**
  The metadata of the specified dataset as returned by the API.
* **Return type:**
  dict
* **Raises:**
  **requests.HTTPError** – If the HTTP request to the API fails.

### sparc_fuse_core.get_sparc_datasets_by_id(ids)

### sparc_fuse_core.list_primary_files(dataset_id)

Retrieve primary files from a dataset’s metadata.

* **Parameters:**
  **dataset_id** – The unique identifier of the dataset.
* **Raises:**
  **Any exceptions raised by fetch_dataset_metadata.** – 

### sparc_fuse_core.list_sparc_datasets(max_id=1000)

Retrieves and categorizes SPARC datasets by their type.

This function queries the metadata client for datasets with IDs in the range 0 to max_id (inclusive),
then counts and groups the datasets by their type name. It prints the response and a summary of dataset
type counts.

* **Parameters:**
  **max_id** (*int* *,* *optional*) – The maximum dataset ID to include in the query. Defaults to 1000.
* **Returns:**
  A mapping from dataset type names to lists of dataset IDs belonging to each type.
* **Return type:**
  dict

### sparc_fuse_core.print_project_metadata(metadata)

Prints the ‘item’ field from the provided metadata dictionary in a formatted JSON structure.

* **Parameters:**
  **metadata** (*dict*) – A dictionary containing project metadata. Expected to have an ‘item’ key.
* **Returns:**
  None
