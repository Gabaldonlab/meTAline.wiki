## Overview
This script automates the preparation of a greasy array job for submitting multiple MeTAline jobs in a high-performance computing (HPC) cluster.

## Features
- Generates configuration files for MeTAline.
- Splits jobs into job lists for parallel execution.
- Creates a SLURM job submission script for execution.

## Installation
Clone the repository and navigate to the script directory:
```sh
git clone https://github.com/gabaldonlab/metaline
cp ./meTAline/lib/config/prepare_greasy_array_job.py /usr/local/bin/metaline-prepare-greasy-array-job
chmod +x /usr/local/bin/metaline-prepare-greasy-array-job
```

## Usage
Run the script with the required arguments as follows:

> [!IMPORTANT]
> The arguments for `--generate_config_cmd`, `--metaline_cmd` and `--greasy_cmd` must be quoted (E.G.: `--generate_config_cmd "singularity run --cleanenv /gpfs/projects/bsc40/project/pipelines/meTAline/meTAline-0.8.0-alpha/metaline.sif metaline-generate-config"`)

```sh
metaline-prepare-greasy-array-job \
    --basedir /gpfs/projects/bsc40/current/dmajer/metaline-greasy-testy \
    --generate_config_cmd "singularity run --cleanenv /gpfs/projects/bsc40/project/pipelines/meTAline/meTAline-0.8.0-alpha/metaline.sif metaline-generate-config" \
    --metaline_cmd "module load singularity && singularity run --cleanenv /gpfs/projects/bsc40/project/pipelines/meTAline/meTAline-0.8.0-alpha/metaline.sif metaline -r all -j 16 --configfile" \
    --greasy_cmd "/apps/GPP/GREASY/2.2.4.1/INTEL/IMPI/bin/greasy" \
    --reference_genome /gpfs/projects/bsc40/project/pipelines/WGS/reference_genomes/index/T2T/T2T \
    --krakendb /gpfs/projects/bsc40/project/pipelines/WGS/KRAKEN2_DB/KRAKEN2_DB_COMPLETE \
    --reads_directory /gpfs/projects/bsc40/current/okhannous/MeTAline_paper/BMC_version/raw_data \
    --fastq_extension fq.gz \
    --metaphlan-db /gpfs/projects/bsc40/current/okhannous/Metaphlan4/db \
    --metaphlan-index mpa_vJun23_CHOCOPhlAnSGB_202307 \
    --n_db /gpfs/projects/bsc40/project/pipelines/WGS/metaPhlan/metaPhla-db/chocophlan \
    --protein-db /gpfs/projects/bsc40/project/pipelines/WGS/metaPhlan/metaPhla-db/uniref \
    --max_workers 4 \
    --joblist_size 2
```

### Required Arguments
- `--basedir` → Base directory for output files.
- `--generate_config_cmd` → Command to generate MeTAline config files.
- `--metaline_cmd` → Command to execute MeTAline.
- `--greasy_cmd` → Command to execute Greasy.
- `--reference_genome` → Path to the indexed reference genome.
- `--krakendb` → Path to the Kraken database.
- `--reads_directory` → Directory containing FASTQ read files.
- `--fastq_extension` → Extension of FASTQ files (default: `fq.gz`).
- `--metaphlan-db` → Path to the Metaphlan database.
- `--metaphlan-index` → Name of the Metaphlan database index.
- `--n_db` → Path to the nucleotide search database.
- `--protein-db` → Path to the protein search database.
- `--max_workers` → Number of parallel workers (default: 4).
- `--joblist_size` → Number of commands per job list file (default: 2).

## Workflow
1. Extracts common prefixes from FASTQ files in the reads directory.
2. Generates MeTAline configuration files for each prefix.
3. Executes the configuration generation commands in parallel.
4. Constructs and writes job list files for greasy execution.
5. Writes a SLURM submission script to manage job execution.

## Output Files
- **Configs Directory**: Stores generated MeTAline config files.
- **Job List Files**: Stores job batch files for `greasy`.
- **`list_greasy.txt`**: List of `greasy` execution commands.
- **`launch_metaline.job`**: SLURM job submission script.

## SLURM Job Submission
> [!IMPORTANT]
> It is important for different users to review and adjust the `launch_metaline.job` file according to their HPC cluster's SLURM setup.

Once the script has generated the necessary files, and the `launch_metaline.job` has been reviewed corresponding to your cluster's Slurm setup, submit the job using:
```sh
sbatch launch_metaline.job
```
