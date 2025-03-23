meTAline is written for single input execution, without managing it's own parallelization, which simplifies development, debugging, and maintenance while avoiding parallelization issues.
If you want to parallelize multiple meTAline executions, external tools like `GREASY arrays with SLURM` provide flexible parallelization, allowing users to control resource allocation dynamically. This approach enhances scalability, enabling execution across multiple computational nodes or even machines without modifying the tool itself. It also improves fault isolation, robustness, and composability within Unix pipelines and automation scripts. By keeping the tool "single-input", you maximize portability and efficiency while leaving parallel execution to specialized tools.

With meTAline we provide the [metaline-prepare-greasy-array-job](https://github.com/Gabaldonlab/meTAline/wiki/Metaline-prepare-greasy-array-job) CLI tool to pre-generate the config files and metaline commands for a greasy array job launch on SLURM based compute nodes.

> [!IMPORTANT]
> It is important for different users to review and adjust the `launch_metaline.job` file according to their HPC cluster's SLURM setup because


**EXAMPLE**

1. Download samples:
```sh
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/003/ERR1018263/ERR1018263_2.fastq.gz  # ERR1018263
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/003/ERR1018263/ERR1018263_1.fastq.gz  # ERR1018263

wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/004/ERR1018234/ERR1018234_2.fastq.gz  # ERR1018234
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/004/ERR1018234/ERR1018234_1.fastq.gz  # ERR1018234

wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/002/ERR1018192/ERR1018192_1.fastq.gz  # ERR1018192
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/002/ERR1018192/ERR1018192_2.fastq.gz  # ERR1018192

wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/008/ERR1018218/ERR1018218_1.fastq.gz  # ERR1018218
wget -nc ftp://ftp.sra.ebi.ac.uk/vol1/fastq/ERR101/008/ERR1018218/ERR1018218_2.fastq.gz  # ERR1018218
```

2. In the HPC cluster execute the following provided shell scripts in order:



ORIGINAL:

In hpc:

Create configs automatically: /gpfs/projects/bsc40/current/okhannous/MeTAline_paper/BMC_version/raw_data/make_configs.sh

Make greasy list:
/gpfs/projects/bsc40/current/okhannous/MeTAline_paper/BMC_version/raw_data/OUT/make_joblist_and_greasylist.sh

Launch the jobs in arrays:
/gpfs/projects/bsc40/current/okhannous/MeTAline_paper/BMC_version/raw_data/job_array_olfat.job

JOB FILE:
/gpfs/projects/bsc40/current/okhannous/MeTAline_paper/BMC_version/raw_data/job_array_olfat.job
OUTPUT:
/gpfs/projects/bsc40/current/okhannous/MeTAline_paper/BMC_version/raw_data/OUT
~/OUT/ERR1018192
~/OUT/ERR1018218
~/OUT/ERR1018234
~/OUT/ERR1018263


