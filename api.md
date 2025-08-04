# 📘 API Reference
# Documentation

### sparc_fuse_core.consolidate_s3_metadata(bucket, remote_path, region='eu-north-1')

Consolidates Zarr metadata for a given S3 bucket and remote path.

This function connects to an S3 bucket using the specified region, accesses the Zarr store at the given remote path,
and consolidates its metadata to improve read performance and compatibility.

* **Parameters:**
  * **bucket** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Name of the S3 bucket containing the Zarr store.
  * **remote_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Path within the S3 bucket to the Zarr store.
  * **region** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – AWS region where the S3 bucket is located. Defaults to “eu-north-1”.
* **Raises:**
  * **zarr.errors.PathNotFoundError** – If the specified path does not exist in the S3 bucket.
  * **botocore.exceptions.BotoCoreError** – If there is an error connecting to S3.

### sparc_fuse_core.convert_imaging_file(local_path: [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path), \*, output_dir: [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path), ome_zarr_version: [str](https://docs.python.org/3/library/stdtypes.html#str) | [None](https://docs.python.org/3/library/constants.html#None) = None, method: [str](https://docs.python.org/3/library/stdtypes.html#str) = 'dask_image_gaussian', output_scale: [str](https://docs.python.org/3/library/stdtypes.html#str) = '3') → [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path)

Converts *local_path* to an OME-Zarr store and returns its Path.

* RGB images (.jpg/.png/…) are re-packed to channel-first OME-TIFF.
* ND2 is converted with nd2reader.
* LIF + a long list of bio-formats-compatible slide formats go through
  bfconvert.
* Plain TIFFs are sent directly to ngff-zarr.
* Everything else is attempted “as is” (ngff-zarr can open many types).

* **Parameters:**
  * **local_path** (*Path*) – Path to the input imaging file.
  * **output_dir** (*Path*) – Directory where the OME-Zarr store will be created.
  * **ome_zarr_version** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *|* *None* *,* *optional*) – OME-Zarr version to use. Defaults to a module-level default if None.
  * **method** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – Downsampling method for ngff-zarr. Defaults to “dask_image_gaussian”.
  * **output_scale** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – Output scale for ngff-zarr. Defaults to “3”.
* **Returns:**
  Path to the generated OME-Zarr store.
* **Return type:**
  Path
* **Raises:**
  [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If an RGB image does not have the expected shape.

### sparc_fuse_core.create_xarray_zarr_from_raw(bucket, raw_zarr_path, xarray_zarr_path, region='eu-north-1')

Reads raw Zarr data from an S3 bucket, constructs an xarray Dataset, and writes it back to S3 in Zarr format.

* **Parameters:**
  * **bucket** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Name of the S3 bucket containing the Zarr data.
  * **raw_zarr_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Path within the S3 bucket to the raw Zarr store.
  * **xarray_zarr_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Path within the S3 bucket where the xarray Zarr store will be saved.
  * **region** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – AWS region name for the S3 bucket (default is “eu-north-1”).

### Notes

- Assumes the raw Zarr store contains “signals” and “time” arrays.
- The resulting xarray Dataset will have dimensions (“channel”, “time”), where “channel” is inferred from the shape of “signals”.
- Requires s3fs, zarr, xarray, and numpy to be installed.

### sparc_fuse_core.download_and_convert_sparc_data(dataset_id: [int](https://docs.python.org/3/library/functions.html#int), primary_paths=None, \*, output_dir: [str](https://docs.python.org/3/library/stdtypes.html#str) | [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path) = './output', descriptors_dir: [str](https://docs.python.org/3/library/stdtypes.html#str) | [Path](https://docs.python.org/3/library/pathlib.html#pathlib.Path) = './mapping_schemes', file_format: [str](https://docs.python.org/3/library/stdtypes.html#str) = 'npz', overwrite: [bool](https://docs.python.org/3/library/functions.html#bool) = False)

Download → convert → clean-up pipeline.

Imaging files are routed through convert_imaging_file;
everything else goes through the descriptor-based mapper.
Raw downloads are stored only in a TemporaryDirectory and are
deleted as soon as conversion finishes.

* **Parameters:**
  * **dataset_id** ([*int*](https://docs.python.org/3/library/functions.html#int)) – The unique identifier of the SPARC dataset to process.
  * **primary_paths** ([*list*](https://docs.python.org/3/library/stdtypes.html#list) *[*[*str*](https://docs.python.org/3/library/stdtypes.html#str) *]*  *|* [*str*](https://docs.python.org/3/library/stdtypes.html#str) *|* *None* *,* *optional*) – List of relative paths to primary files within the dataset.
    If None, all primary files will be fetched from the dataset metadata.
  * **output_dir** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *|* *Path* *,* *optional*) – Directory where converted files will be saved. Defaults to “./output”.
  * **descriptors_dir** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *|* *Path* *,* *optional*) – Directory containing mapping descriptors. Defaults to “./mapping_schemes”.
  * **file_format** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – Output file format for standardized data. Defaults to “npz”.
  * **overwrite** ([*bool*](https://docs.python.org/3/library/functions.html#bool) *,* *optional*) – If True, existing standardized files will be overwritten. Defaults to False.
* **Returns:**
  A list of dictionaries containing the results of the conversion process for each file.
  : Each dictionary includes:
    : - rel_path: Relative path of the file within the dataset.
      - local_path: Temporary local path where the file was downloaded.
      - std_path: Path to the standardized output file.
      - descriptor_id: ID of the mapping descriptor used (if applicable).
      - mapping_score: Score of the mapping (if applicable).
      - status: Status of the processing (“ok”, “pending”, “failed”, “unsupported”).
      - error: Error message if processing failed.
* **Return type:**
  [list](https://docs.python.org/3/library/stdtypes.html#list)[[dict](https://docs.python.org/3/library/stdtypes.html#dict)]
* **Raises:**
  * [**ValueError**](https://docs.python.org/3/library/exceptions.html#ValueError) – If no primary files are found to process.
  * [**RuntimeError**](https://docs.python.org/3/library/exceptions.html#RuntimeError) – If the download fails or the file cannot be processed.
  * [**FileNotFoundError**](https://docs.python.org/3/library/exceptions.html#FileNotFoundError) – If no matching file is found in the dataset for the given relative path.
  * [**Exception**](https://docs.python.org/3/library/exceptions.html#Exception) – For any other errors encountered during the download or conversion process.

### Notes

- The function uses a temporary directory for downloading files, which is automatically cleaned up after processing.
- The output directory is created if it does not exist.
- Metadata from the SPARC dataset is fetched and included in the standardized output.
- The function supports both imaging and time series data, routing them through appropriate conversion methods.

### sparc_fuse_core.download_and_move_sparc_file(rel_path, dataset_id, output_dir)

Downloads a file from a SPARC dataset using the provided relative path and dataset ID,
then moves the downloaded file to the specified output directory.

The function ensures the relative path starts with ‘primary/’, constructs the appropriate
query path for the SPARC API, and handles file download and movement. If the file is not
found or an error occurs during download or movement, an error message is printed.

* **Parameters:**
  * **rel_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The relative path to the file within the SPARC dataset.
  * **dataset_id** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The identifier of the SPARC dataset to download from.
  * **output_dir** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The directory where the downloaded file should be moved.
* **Raises:**
  * [**FileNotFoundError**](https://docs.python.org/3/library/exceptions.html#FileNotFoundError) – If no matching file is found in the SPARC dataset.
  * [**Exception**](https://docs.python.org/3/library/exceptions.html#Exception) – For any other errors encountered during download or file movement.

### sparc_fuse_core.fetch_dataset_metadata(dataset_id)

Fetches metadata for a specified dataset from the Pennsieve Discover API.

* **Parameters:**
  **dataset_id** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *or* [*int*](https://docs.python.org/3/library/functions.html#int)) – The unique identifier of the dataset to fetch metadata for.
* **Returns:**
  The metadata of the specified dataset as returned by the API.
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)
* **Raises:**
  **requests.HTTPError** – If the HTTP request to the API fails.

### sparc_fuse_core.generate_and_upload_manifest(dataset_id, bucket, xarray_zarr_path, region='eu-north-1')

Generates a manifest JSON file for a given dataset and uploads it to an S3 bucket.

* **Parameters:**
  * **dataset_id** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The unique identifier for the dataset.
  * **bucket** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The name of the S3 bucket where the manifest will be uploaded.
  * **xarray_zarr_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The path to the Zarr dataset within the S3 bucket.
  * **region** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – The AWS region where the S3 bucket is located. Defaults to “eu-north-1”.
* **Raises:**
  [**subprocess.CalledProcessError**](https://docs.python.org/3/library/subprocess.html#subprocess.CalledProcessError) – If the AWS CLI command fails during upload.

The manifest contains metadata about the dataset, including its ID, Zarr path, generation timestamp, and file format.

### sparc_fuse_core.get_sparc_datasets_by_id(ids)

Retrieve SPARC datasets from the metadata client by their IDs and group them by type.

* **Parameters:**
  **ids** ([*int*](https://docs.python.org/3/library/functions.html#int) *,* [*list*](https://docs.python.org/3/library/stdtypes.html#list) *,* [*tuple*](https://docs.python.org/3/library/stdtypes.html#tuple) *, or* [*set*](https://docs.python.org/3/library/stdtypes.html#set)) – A single dataset ID or a collection of dataset IDs to query.
* **Returns:**
  A dictionary mapping dataset type names to lists of dataset IDs that belong to each type.
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)
* **Raises:**
  [**TypeError**](https://docs.python.org/3/library/exceptions.html#TypeError) – If the input is not an int, list, tuple, or set.

### Notes

- The function prints the constructed query and the response for debugging purposes.
- If a dataset does not have a valid type, it is grouped under the key “<invalid type>”.
- If a dataset does not have an ID, it is represented as “<no id>” in the result.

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
  **max_id** ([*int*](https://docs.python.org/3/library/functions.html#int) *,* *optional*) – The maximum dataset ID to include in the query. Defaults to 1000.
* **Returns:**
  A mapping from dataset type names to lists of dataset IDs belonging to each type.
* **Return type:**
  [dict](https://docs.python.org/3/library/stdtypes.html#dict)

### sparc_fuse_core.open_zarr_from_s3(bucket, zarr_path, region='eu-north-1')

Lazily open a Zarr dataset stored in an S3 bucket using Xarray.

* **Parameters:**
  * **bucket** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Name of the S3 bucket containing the Zarr dataset.
  * **zarr_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – Path to the Zarr dataset within the S3 bucket.
  * **region** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – AWS region where the S3 bucket is located. Defaults to “eu-north-1”.
* **Returns:**
  The opened Zarr dataset as an Xarray Dataset object.
* **Return type:**
  xarray.Dataset

### Notes

- Requires appropriate AWS credentials to access the S3 bucket.
- The function sets the AWS_DEFAULT_REGION environment variable if not already set.
- The Zarr dataset must be consolidated.

### sparc_fuse_core.print_project_metadata(metadata)

Prints the ‘item’ field from the provided metadata dictionary in a formatted JSON structure.

* **Parameters:**
  **metadata** ([*dict*](https://docs.python.org/3/library/stdtypes.html#dict)) – A dictionary containing project metadata. Expected to have an ‘item’ key.
* **Returns:**
  None

### sparc_fuse_core.upload_to_s3(local_path, bucket, remote_path, region='eu-north-1')

Uploads files from a local directory to an AWS S3 bucket using the AWS CLI.

* **Parameters:**
  * **local_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The local directory path to upload.
  * **bucket** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The name of the target S3 bucket.
  * **remote_path** ([*str*](https://docs.python.org/3/library/stdtypes.html#str)) – The destination path within the S3 bucket.
  * **region** ([*str*](https://docs.python.org/3/library/stdtypes.html#str) *,* *optional*) – The AWS region where the bucket is located. Defaults to “eu-north-1”.
* **Raises:**
  [**subprocess.CalledProcessError**](https://docs.python.org/3/library/subprocess.html#subprocess.CalledProcessError) – If the AWS CLI command fails.

