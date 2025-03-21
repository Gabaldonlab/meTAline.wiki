meTAline is written for single input execution, without managing it's own parallelization, which simplifies development, debugging, and maintenance while avoiding parallelization issues.
If you want to parallelize multiple meTAline executions, external tools like `GREASY arrays with SLURM` provide flexible parallelization, allowing users to control resource allocation dynamically. This approach enhances scalability, enabling execution across multiple computational nodes or even machines without modifying the tool itself. It also improves fault isolation, robustness, and composability within Unix pipelines and automation scripts. By keeping the tool "single-input", you maximize portability and efficiency while leaving parallel execution to specialized tools.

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

2.2. Create configs automatically:
```sh
./make_configs.sh
```

2.3. Make greasy list:
```sh
./OUT/make_joblist_and_greasylist.sh
```

2.4. Launch the jobs in arrays:
```sh
sbatch ./job_array_olfat.job
```

JOB FILE:
/gpfs/projects/bsc40/current/okhannous/MeTAline_paper/BMC_version/raw_data/job_array_olfat.job

**OUTPUT:**
./OUT
./OUT/ERR1018192
./OUT/ERR1018218
./OUT/ERR1018234
./OUT/ERR1018263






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


