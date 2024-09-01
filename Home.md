# Data Pipeline Project Guide

[TOC]

## Introduction

This guide provides a step-by-step tutorial for manually collecting single-cell data from public databases. The project covers data inclusion and exclusion criteria, automated downloading, data import, preprocessing, and final upload to LaminDB.

## Data Collection

To start, you need to collect relevant dataset information and fill it into the [Data_collection](https://netorgft12480156.sharepoint.com/:x:/r/sites/cartabio.ai-AIUnitDataPipeline/_layouts/15/Doc2.aspx?action=edit&sourcedoc=%7Bb141dc76-dd8e-4a4b-95ad-88a005c4c9d5%7D&wdOrigin=TEAMS-WEB.teamsSdk_ns.rwc&wdExp=TEAMS-TREATMENT&wdhostclicktime=1723374042930&web=1) document.

**Currently, we are only collecting single-cell datasets from GEO, requiring the data to include an integer matrix of counts.**

### Data Collection Fields

| **Field**               | **Description**                                              | **Example 1**                                                | **Example 2**                                                |
| ----------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| **project_id**          | A unique identifier for the project. Default is one project per publication. | CP000001                                                     | CP000002                                                     |
| **dataset_id**          | A unique identifier for the dataset within the project. One `source_id` per dataset. | CD0000001                                                    | CD0000002                                                    |
| **source_id**           | The ID of the source from which the dataset is obtained, typically corresponding to a repository like GEO or EBI. | GSE176201                                                    | E-MTAB-10026-CITE                                            |
| **manual_download_dir** | The directory path where manually downloaded data is stored. Leave empty if not required for auto-download. Can also be filled in for easy testing without re-downloading. | (empty)                                                      | /home/ubuntu/kchen/data_pipeline1/CD0000002                  |
| **file_type**           | The format of the data files, such as 10x, count, AnnData, Seurat, SingleCellExperiment etc. Note the distinction between 10x and count; count usually refers to an integer matrix with barcodes as columns and genes as rows. | 10x                                                          | AnnData                                                      |
| **meta_file_pattern**   | The pattern or filename used for metadata files.             | FALSE                                                        | annotation_200112.csv                                        |
| **data_type**           | The type of data, such as CITE-seq, RNA-seq, etc. See [HCA](https://explore.data.humancellatlas.org/projects) for examples. | CITE-seq                                                     | CITE-seq                                                     |
| **species**             | The species from which the data was derived. See [Cellxgene](https://cellxgene.cziscience.com/datasets) for examples. | Homo sapiens                                                 | Homo sapiens                                                 |
| **diseases**            | The disease or condition being studied in the dataset. See [HCA](https://explore.data.humancellatlas.org/projects) for examples. | COVID-19                                                     | COVID-19                                                     |
| **tissue_type**         | The type of tissue from which the data was collected.        | Blood/BALF                                                   | Blood                                                        |
| **has_disease_status**  | Indicates whether the dataset includes information about disease status (TRUE/FALSE). | TRUE                                                         | TRUE                                                         |
| **has_cell_type**       | Indicates whether the dataset includes information about cell types (TRUE/FALSE). | TRUE                                                         | TRUE                                                         |
| **has_gender**          | Indicates whether the dataset includes information about gender (TRUE/FALSE). | TRUE                                                         | TRUE                                                         |
| **has_age**             | Indicates whether the dataset includes information about age (TRUE/FALSE). | TRUE                                                         | TRUE                                                         |
| **has_raw_data**        | Indicates whether raw data is available (TRUE/FALSE/Restrict). | TRUE                                                         | Restrict                                                     |
| **library_protocol**    | The protocol used for library preparation, such as 10x CITE-seq. See [HCA](https://explore.data.humancellatlas.org/projects) for examples. | 10x CITE-seq                                                 | 10x CITE-seq                                                 |
| **pubmed_id**           | The PubMed ID for the publication related to the dataset. See [HCA](https://explore.data.humancellatlas.org/projects) for examples. | 34591653                                                     | 33879890                                                     |
| **publication_title**   | The title of the publication associated with the dataset.    | Immune signatures underlying post-acute COVID-19 lung sequelae | Single-cell multi-omics analysis of the immune response in COVID-19 |
| **record bugs**         | Notes or bugs recorded during data handling or processing.   |                                                              |                                                              |


## Data Process

### Running the Script

1. **Login to AWS Server**

   ```bash
   ssh -i YOUR_LOCAL_DIR/cartabio-ai.pem ubuntu@52.90.191.81
   ```

2. **Create Your Home Directory**

   ```bash
   mkdir ~/YOUR_NAME
   ```

3. **Launch the Processing Script**

   You can run the script with just the `source_id` or specify a step to start from:

   ```bash
   # bash -i run_data_pipeline.sh [source_id] [step]
   
   bash -i run_data_pipeline.sh GSE161382 3
   
   ```

   The `~/data_pipeline` directory is added to the environment, so the default path for `run_data_pipeline.sh` is `~/data_pipeline/run_data_pipeline.sh`.

   ```markdown
   Directory Structure
   .
   ├── R
   │ ├── convertAnn.R
   │ └── scfetch
   ├── bash
   │ ├── download_xlsx.sh
   │ └── run_data_pipeline.sh
   ├── python
   │ ├── 1-qc.py
   │ └── 2-lamindb-aws.py
   └── run_data_pipeline.sh
   ```

```
### Reporting Bugs

The script will indicate if an error occurs during a specific step. For example:

```yaml
Error in step 6: Python script 2-lamindb-aws.py execution failed.
```

Record the `source_id` and the error details, then report them.

### Pipeline Steps Summary

1. **Step 1: Download Data**
   - Downloads necessary data files.

2. **Step 2: Convert Data**
   - Preprocesses data using an R script within a Docker container.

3. **Step 3: Activate Environment**
   - Activates the Conda environment required for the pipeline.

4. **Step 4: Log in to Data Platform**
   - Logs into the Lamin data management platform.

5. **Step 5: Quality Control**
   - Runs a Python script for data quality control.

6. **Step 6: Upload Data**
   - Executes a Python script to upload the processed data to AWS and LaminDB, with retry logic if necessary.

You can also review the code details on [Mindomo](https://www.mindomo.com/mindmap/b395d4b79df44d80aaa02824974c1cc9).