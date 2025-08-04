## 🚀 Quick start

### Command-line interface

```bash
# Clone and install
git clone https://github.com/SPARC-FAIR-Codeathon/2025-team-B.git
cd 2025-team-B/sparcfuse
pip install -e .
cd ..
```

```bash
# Bulk convert primary files of an entire dataset
sparc-fuse 224 --output-dir ./converted
```

https://github.com/user-attachments/assets/f9b51477-b41a-4a96-813b-359fc8919746



```bash
# Convert a file
sparc-fuse 224 primary/sub-ChAT-Male-Subject-1/20_1021.acq --output-dir ./converted
```


https://github.com/user-attachments/assets/1b54a944-55aa-4a29-a013-b7ee97acf08c



```bash
# View options
sparc-fuse --help
```

<img width="1000" alt="sparc-fuse --help" src="https://github.com/user-attachments/assets/ed0e750b-25da-4079-aef4-91ae86179843" />

---

### Use as a Python library

#### Try it out on oSPARC

<p align="center">
<a href="https://osparc.io/#/study/06fbaa3a-6fbc-11f0-bae3-0242ac179953" target="_blank">
<img width="600"alt="run_on_osparc" src="https://github.com/user-attachments/assets/af2e1bf5-d649-490d-a858-e88ab42e154c" />
</a>
</p>
<br/>
<img width="1000" alt="oSPARC_modules" src="https://github.com/user-attachments/assets/c5222c37-c3d9-419b-922c-64e090ab95f8" />

>💡 **Note:** You will have to run the install_sparc_fuse.ipnyb notebook to install all dependencies before working with sparc-fuse

#### Or proceed locally
##### 0 – Clone the project
```python
git clone https://github.com/SPARC-FAIR-Codeathon/2025-team-B.git
cd 2025-team-B
```

##### 1 – Convert a single primary file

```python
from sparc_fuse_core import download_and_convert_sparc_data, list_primary_files

DATASET_ID = 224  # Any valid SPARC dataset ID

files, _ = list_primary_files(DATASET_ID)
print("primary files:", [f["path"] for f in files])

download_and_convert_sparc_data(
    DATASET_ID,
    primary_paths=files[0]["path"].replace("files/", ""),
    output_dir="./output_single",
    file_format="zarr"
)
```


https://github.com/user-attachments/assets/d1361453-c696-4ad8-b893-309cfd2068c4


##### 2 – Bulk-convert an entire dataset

```python
from sparc_fuse_core import download_and_convert_sparc_data, list_primary_files

DATASET_ID = 224  # Any valid SPARC dataset ID

bulk_report = download_and_convert_sparc_data(
    DATASET_ID,
    output_dir="./output_bulk",
    file_format="zarr"
)

from pprint import pprint
pprint(bulk_report)
```


https://github.com/user-attachments/assets/2d56b94f-a4a7-45e5-8e2c-343e355ca5be


##### 3 – Convert a subset of primary files

```python
from sparc_fuse_core import download_and_convert_sparc_data, list_primary_files

DATASET_ID = 224  # Any valid SPARC dataset ID

# Grab (for example) the first three primary files
files, _ = list_primary_files(DATASET_ID)
subset_paths = [f["path"].replace("files/", "") for f in files[:3]]

report = download_and_convert_sparc_data(
    DATASET_ID,
    primary_paths=subset_paths,   # any iterable works
    output_dir="./output_subset",
    file_format="npz",
    overwrite=True                # regenerate if outputs already exist
)

from pprint import pprint
pprint(report)
```


https://github.com/user-attachments/assets/ea2a9a06-2f75-425e-acd9-be26f2c93b7e


> **Tip:** `file_format` accepts `"zarr"`, `"zarr.zip"`, `"npz"`, or `"mat"`. Choose the one that best matches your downstream workflow.

---
