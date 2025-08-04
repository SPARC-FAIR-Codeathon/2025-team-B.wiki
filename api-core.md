# sparc_fuse_core.py - Function Documentation

## fetch_dataset_metadata

```python
def fetch_dataset_metadata(dataset_id):
```

Fetches metadata for a specified dataset from the Pennsieve Discover API.

**Args:**
- `dataset_id` (str or int): The unique identifier of the dataset to fetch metadata for.

**Returns:**
- `dict`: The metadata of the specified dataset as returned by the API.

**Raises:**
- `requests.HTTPError`: If the HTTP request to the API fails.

---

## list_primary_files

```python
def list_primary_files(dataset_id):
```

Retrieve primary files from a dataset's metadata.

**Args:**
- `dataset_id` (str): The unique identifier of the dataset.

**Returns:**
- `tuple`: A tuple containing:
  - `primary_files` (list): A list of file dictionaries whose paths start with "files/primary/".
  - `metadata` (dict): The complete metadata dictionary for the dataset.

**Raises:**
- Any exceptions raised by `fetch_dataset_metadata`.

---

## print_project_metadata

```python
def print_project_metadata(metadata):
```

Prints the 'item' field from the provided metadata dictionary in a formatted JSON structure.

**Args:**
- `metadata` (dict): A dictionary containing project metadata. Expected to have an 'item' key.

**Returns:**
- `None`

---

## download_and_move_sparc_file

```python
def download_and_move_sparc_file(rel_path, dataset_id, output_dir):
```

Downloads a file from a SPARC dataset using the provided relative path and dataset ID, then moves the downloaded file to the specified output directory.

The function ensures the relative path starts with 'primary/', constructs the appropriate query path for the SPARC API, and handles file download and movement. If the file is not found or an error occurs during download or movement, an error message is printed.

**Args:**
- `rel_path` (str): The relative path to the file within the SPARC dataset.
- `dataset_id` (str): The identifier of the SPARC dataset to download from.
- `output_dir` (str): The directory where the downloaded file should be moved.

**Raises:**
- `FileNotFoundError`: If no matching file is found in the SPARC dataset.
- `Exception`: For any other errors encountered during download or file movement.

---

## list_sparc_datasets

```python
def list_sparc_datasets(max_id=1000):
```

Retrieves and categorizes SPARC datasets by their type.

This function queries the metadata client for datasets with IDs in the range 0 to `max_id` (inclusive), then counts and groups the datasets by their type name. It prints the response and a summary of dataset type counts.

**Args:**
- `max_id` (int, optional): The maximum dataset ID to include in the query. Defaults to 1000.

**Returns:**
- `dict`: A mapping from dataset type names to lists of dataset IDs belonging to each type.

---

## get_sparc_datasets_by_id

```python
def get_sparc_datasets_by_id(ids):
```

Retrieve SPARC datasets from the metadata client by their IDs and group them by type.

**Args:**
- `ids` (int, list, tuple, or set): A single dataset ID or a collection of dataset IDs to query.

**Returns:**
- `dict`: A dictionary mapping dataset type names to lists of dataset IDs that belong to each type.

**Raises:**
- `TypeError`: If the input is not an int, list, tuple, or set.

**Notes:**
- The function prints the constructed query and the response for debugging purposes.
- If a dataset does not have a valid type, it is grouped under the key "<invalid type>".
- If a dataset does not have an ID, it is represented as "<no id>" in the result.

---

## _run

```python
def _run(cmd: list[str]) -> None:
```

Executes a command using subprocess.run and raises a RuntimeError with detailed output if the command fails.

**Args:**
- `cmd` (list[str]): The command and its arguments to execute as a list of strings.

**Raises:**
- `RuntimeError`: If the command returns a non-zero exit code, includes the command, stdout, and stderr in the error message.

---

## convert_imaging_file

```python
def convert_imaging_file(
    local_path: Path,
    *,
    output_dir: Path,
    ome_zarr_version: str | None = None,
    method: str = "dask_image_gaussian",
    output_scale: str = "3",
) -> Path:
```

Converts imaging files to OME-Zarr format using intelligent format-specific preprocessing.

This function serves as a universal converter for diverse microscopy and imaging formats, routing them through appropriate conversion pathways to produce standardized OME-Zarr output. The conversion follows a two-stage pipeline: format-specific preprocessing to OME-TIFF, followed by OME-Zarr conversion.

**Format Support:**
- **RGB images** (.jpg/.png/.bmp): Converted from HWC to CYX layout
- **ND2 files**: Processed with nd2reader for multi-frame or single-frame extraction  
- **Bio-Formats** (.lif/.czi/.vsi/etc.): Converted using bfconvert tool
- **TIFF files**: Processed directly without intermediate conversion
- **Other formats**: Attempted directly through ngff-zarr

**Parameters:**
- `local_path` (Path): Path to the input imaging file to convert.
- `output_dir` (Path): Directory where the OME-Zarr store will be created.
- `ome_zarr_version` (str | None, optional): OME-Zarr specification version to use. Defaults to module-determined version (0.4 for Zarr<3, 0.5 for Zarr≥3).
- `method` (str, optional): Downsampling method for ngff-zarr pyramid generation. Defaults to "dask_image_gaussian".
- `output_scale` (str, optional): Number of pyramid levels to generate. Defaults to "3".

**Returns:**
- `Path`: Path to the generated OME-Zarr store directory.

**Raises:**
- `ValueError`: If an RGB image does not have the expected HxWxC shape with 3 or 4 channels.
- `RuntimeError`: If external command execution (bfconvert, ngff-zarr) fails.

**Notes:**
- Creates temporary OME-TIFF files for format conversion, automatically cleaned up
- Preserves full dynamic range for scientific data (16-bit for ND2)
- Generates multi-resolution pyramids for efficient visualization
- Uses dask-based processing for memory-efficient handling of large datasets

---

## download_and_convert_sparc_data

```python
def download_and_convert_sparc_data(
    dataset_id: int,
    primary_paths=None,
    *,
    output_dir: str | Path = "./output",
    descriptors_dir: str | Path = "./mapping_schemes",
    file_format: str = "npz",
    overwrite: bool = False,
):
```

Comprehensive SPARC dataset processing pipeline that downloads, converts, and standardizes scientific data files.

This function implements a complete data processing workflow that handles both imaging and time-series data from SPARC datasets. It automatically routes files through appropriate conversion pathways based on file format, applies intelligent mapping descriptors, and produces standardized outputs with rich metadata.

**Processing Pipeline:**
1. **Download**: Files are downloaded to temporary storage and automatically cleaned up
2. **Format Detection**: Files are categorized as imaging, time-series, or unsupported
3. **Conversion**: 
   - **Imaging files**: Routed through `convert_imaging_file` for OME-Zarr conversion
   - **Time-series files**: Processed using descriptor-based mapping for standardized output
4. **Metadata Integration**: SPARC dataset metadata is embedded in all outputs
5. **Cleanup**: Temporary files are automatically removed after processing

**Parameters:**
- `dataset_id` (int): The unique identifier of the SPARC dataset to process.
- `primary_paths` (list[str] | str | None, optional): Specific file paths to process. If None, all primary files from the dataset are processed.
- `output_dir` (str | Path, optional): Directory for saving converted files. Defaults to "./output".
- `descriptors_dir` (str | Path, optional): Directory containing mapping descriptor files. Defaults to "./mapping_schemes".
- `file_format` (str, optional): Output format for time-series data ("npz", "zarr", "mat"). Defaults to "npz".
- `overwrite` (bool, optional): Whether to overwrite existing output files. Defaults to False.

**Returns:**
- `list[dict]`: Processing results for each file containing:
  - `rel_path`: Original file path within the dataset
  - `local_path`: Temporary download path (for debugging)
  - `std_path`: Path to the standardized output file
  - `descriptor_id`: ID of the mapping descriptor used
  - `mapping_score`: Quality score of the mapping (higher = better)
  - `status`: Processing status ("ok", "failed", "unsupported")
  - `error`: Error message if processing failed

**Supported File Types:**
- **Imaging**: .tif, .tiff, .czi, .nd2, .lsm, .png, .jpg, .lif, .vsi, .ims, etc.
- **Time Series**: .abf, .mat, .smr, .csv, .hdf5, .rhd, .nev, .ns5, .wav, etc.
- **Total**: 40+ scientific data formats

**Raises:**
- `ValueError`: If no primary files are found to process.
- `FileNotFoundError`: If specified files don't exist in the dataset.
- `RuntimeError`: If download or conversion fails.

**Example:**
```python
# Process entire dataset
results = download_and_convert_sparc_data(
    dataset_id=123,
    output_dir="./processed_data",
    file_format="zarr"
)

# Process specific files
results = download_and_convert_sparc_data(
    dataset_id=123,
    primary_paths=["data/experiment1.abf", "images/sample.nd2"],
    overwrite=True
)
```

---

## upload_to_s3

```python
def upload_to_s3(local_path, bucket, remote_path, region="eu-north-1"):
```

Uploads files from a local directory to an AWS S3 bucket using the AWS CLI.

**Args:**
- `local_path` (str): The local directory path to upload.
- `bucket` (str): The name of the target S3 bucket.
- `remote_path` (str): The destination path within the S3 bucket.
- `region` (str, optional): The AWS region where the bucket is located. Defaults to "eu-north-1".

**Raises:**
- `subprocess.CalledProcessError`: If the AWS CLI command fails.

---

## consolidate_s3_metadata

```python
def consolidate_s3_metadata(bucket, remote_path, region="eu-north-1"):
```

Consolidates Zarr metadata for a given S3 bucket and remote path.

This function connects to an S3 bucket using the specified region, accesses the Zarr store at the given remote path, and consolidates its metadata to improve read performance and compatibility.

**Args:**
- `bucket` (str): Name of the S3 bucket containing the Zarr store.
- `remote_path` (str): Path within the S3 bucket to the Zarr store.
- `region` (str, optional): AWS region where the S3 bucket is located. Defaults to "eu-north-1".

**Raises:**
- `zarr.errors.PathNotFoundError`: If the specified path does not exist in the S3 bucket.
- `botocore.exceptions.BotoCoreError`: If there is an error connecting to S3.

---

## create_xarray_zarr_from_raw

```python
def create_xarray_zarr_from_raw(bucket, raw_zarr_path, xarray_zarr_path, region="eu-north-1"):
```

Reads raw Zarr data from an S3 bucket, constructs an xarray Dataset, and writes it back to S3 in Zarr format.

**Parameters:**
- `bucket` (str): Name of the S3 bucket containing the Zarr data.
- `raw_zarr_path` (str): Path within the S3 bucket to the raw Zarr store.
- `xarray_zarr_path` (str): Path within the S3 bucket where the xarray Zarr store will be saved.
- `region` (str, optional): AWS region name for the S3 bucket. Defaults to "eu-north-1".

**Notes:**
- Assumes the raw Zarr store contains "signals" and "time" arrays.
- The resulting xarray Dataset will have dimensions ("channel", "time"), where "channel" is inferred from the shape of "signals".
- Requires `s3fs`, `zarr`, `xarray`, and `numpy` to be installed.

---

## generate_and_upload_manifest

```python
def generate_and_upload_manifest(dataset_id, bucket, xarray_zarr_path, region="eu-north-1"):
```

Generates a manifest JSON file for a given dataset and uploads it to an S3 bucket.

**Args:**
- `dataset_id` (str): The unique identifier for the dataset.
- `bucket` (str): The name of the S3 bucket where the manifest will be uploaded.
- `xarray_zarr_path` (str): The path to the Zarr dataset within the S3 bucket.
- `region` (str, optional): The AWS region where the S3 bucket is located. Defaults to "eu-north-1".

**Raises:**
- `subprocess.CalledProcessError`: If the AWS CLI command fails during upload.

**Notes:**
The manifest contains metadata about the dataset, including its ID, Zarr path, generation timestamp, and file format.

---

## open_zarr_from_s3

```python
def open_zarr_from_s3(bucket, zarr_path, region="eu-north-1"):
```

Lazily open a Zarr dataset stored in an S3 bucket using Xarray.

**Parameters:**
- `bucket` (str): Name of the S3 bucket containing the Zarr dataset.
- `zarr_path` (str): Path to the Zarr dataset within the S3 bucket.
- `region` (str, optional): AWS region where the S3 bucket is located. Defaults to "eu-north-1".

**Returns:**
- `xarray.Dataset`: The opened Zarr dataset as an Xarray Dataset object.

**Notes:**
- Requires appropriate AWS credentials to access the S3 bucket.
- The function sets the AWS_DEFAULT_REGION environment variable if not already set.
- The Zarr dataset must be consolidated.

---

## Module Constants and Configuration

### Supported File Extensions

**Imaging Formats (40+ formats):**
```python
IMAGING_EXTS = {
    ".tif", ".tiff", ".czi", ".nd2", ".lsm", ".jpx", ".svs", ".ims", 
    ".png", ".jpg", ".jpeg", ".bmp", ".vsi", ".jp2", ".roi", ".dm3", 
    ".pxp", ".ipf", ".lif", ".ima", ".mrxs", ".obj", ".avi", ".exf", 
    ".cxd", ".ets"
}
```

**Time Series Formats:**
```python
TIMESERIES_EXTS = {
    ".mat", ".smr", ".csv", ".adicht", ".hdf5", ".h5", ".abf", ".rhd", 
    ".nev", ".ns5", ".ns2", ".ns1", ".smrx", ".wav", ".acq", ".tdx", 
    ".tev", ".tnt", ".tsq", ".eeg", ".vmrk", ".vhdr", ".sev"
}
```

### Default Configuration

- **OME-Zarr Version**: Auto-detected based on Zarr library version (0.4 for Zarr<3, 0.5 for Zarr≥3)
- **AWS Region**: "eu-north-1"
- **Output Format**: "npz" for time-series data
- **Zarr Method**: "dask_image_gaussian" for imaging conversion
- **Output Scale**: "3" (pyramid levels)