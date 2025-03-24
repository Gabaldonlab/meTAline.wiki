## Running in HPC environment <a id="running-in-hpc" />

The MeTAline pipeline is intended to be used in HPC environment, because of its high RAM runtime requirement.
You can find an example job definition file for the SLURM schedular (usually this is used in HPCs) in **./example_hpc_sbatch.job** file.

In the following example SLURM .job file we use some Mare Nostrum 5 (Barcelon Supercomputing Center) specific additional configurations that you can ignore.
Also, the base commands are through the generated Singularity image, which first you need to build on your local machine (because it requires "sudo" permissions, which in most cases not available in HPC machines), then you can copy that built image into the remote HPC machine.

For further information about the build and setup process, visit our Wiki on [Build meTAline singularity image](https://github.com/Gabaldonlab/meTAline/wiki/Build-meTAline-singularity-image)

**EXAMPLE'S CONTENT**

```bash
#!/bin/bash

#SBATCH --job-name=metaline_singularity_test # Job’s name (to trace in)
#SBATCH --output=/hpc-cluster-data/projects/my_project/current/metaline_testing/metaline-test-output/err_out/jobnm_%j.out # Output file, where
#SBATCH --error=/hpc-cluster-data/projects/my_project/current/metaline_testing/metaline-test-output/err_out/jobnm_%j.err # File where the error is written

#SBATCH --ntasks=1 # The number of parallel tasks
#SBATCH --cpus-per-task=24 # Number of CPUs per run task
#SBATCH --tasks-per-node=1 # The number of allocated task/node

#SBATCH --qos=your_quality_of_service # The queue for the job
#SBATCH --account=my_account
#SBATCH --time=24:00:00 # The time you request for the job
#SBATCH --constraint=highmem # To run in highmem nodes

module load singularity

singularity run --cleanenv metaline.sif metaline-generate-config \
    --configFile test_kraken2_standard.json \
    --extension fq.gz \
    --basedir /hpc-cluster-data/projects/my_project/metaline_testing/metaline-test-output \
    --reads-directory /hpc-cluster-data/projects/my_project/metaline_testing/raw_reads_data \
    --reference-genome /hpc-cluster-data/projects/my_project/metaline_testing/reference_genome \
    --krakendb /hpc-cluster-data/projects/my_project/metaline_testing/WGS/KRAKEN2_DB/microbiome_db \
    --sample-barcode metaline_test_barcode \
    --fastq-prefix PONSJIG_165.E5-NEB-UDI \
    --metaphlan_db /hpc-cluster-data/projects/my_project/metaline_testing/Metaphlan4/db \
    --metaphlan_Index mpa_testing_index \
    --n_db /hpc-cluster-data/projects/my_project/metaline_testing/WGS/humann_db \
    --protein_db /hpc-cluster-data/projects/my_project/metaline_testing/WGS/uniref

singularity run --cleanenv metaline.sif metaline \
    -r all \
    -j 16 \
    --configfile test_kraken2_standard.json
```

You can run it with:

```bash
sbatch ./example_hpc_sbatch.job
```

To see more SLURM job examples (using array of greasies for parallelization), you can visit the [examples directory](https://github.com/Gabaldonlab/meTAline/tree/main/examples) !
