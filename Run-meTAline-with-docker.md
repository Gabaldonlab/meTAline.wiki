## Base Docker command

```sh
docker run --rm \
    -v /path/to/input:/app/input \
    -v /path/to/output:/app/output \
    cgenomics/metaline:latest \
    <command_placeholder> /input-directory /output-directory
```

Breakdown of the command:
    `docker run`: Runs the Docker container.
    `--rm`: Removes the container after it finishes running.
    `-v /path/to/input-directory:/input-directory`: Mounts the host's input directory to the /input-directory directory inside the container.
    `-v /path/to/output-directory:/output-directory`: Mounts the host's output directory to the /output-directory directory inside the container.
    `your-docker-image-name`: The name of your Docker image.
    `<command_placeholder> /input-directory /output-directory`: The script is executed with /input-directory and /output-directory as arguments. These are the mounted directories inside the container.

Explanation:
    `/input-directory`: Inside the container, it refers to the directory mounted from /path/to/input on the host.
    `/output-directory`: Inside the container, it refers to the directory mounted from /path/to/output on the host.

Your script will now be able to access the input and output directories using the arguments provided.


## Creation of the config file
```sh
docker run --rm \
    -v /path/to/input-directory:/input-directory \
    -v /path/to/output-directory:/output-directory \
    cgenomics/metaline:latest \
    metaline-generate-config \
        --configFile mock_whole.json \ # Name you want to give to the output configuration file.
        --extension fq.gz \ # Extension of the raw reads files
        --basedir /output-directory/OUT_TEST_MOCK \ # Base directory in which the pipeline will create output
        --reads-directory  /output-directory/test_input  \  # Directory where the fastqs reads are stored
        --reference-genome /output-directory/Genome  \ # Reference genome to make host depletion (optional)
        --krakendb /output-directory/minikraken_8GB_20200312  \ # Kraken2 databse
        --sample-barcode mock \ # Identification of the sample in the output files
        --fastqs V300091236_L01_100 \ # Wildcard parameter corresponding to the basename of the fastq files
        --metaphlan_db /output-directory/Metaphlan4/db \ # Path where the metaphlan4 database is located
        --metaphlan_Index mpa_vJun23_CHOCOPhlAnSGB_202307 \ # Index of the metaphlan4 database
        --n_db  /output-directory/chocophlan \ # Humann database to do the nucleotide search (based on already built annotations)
        --protein_db /output-directory/uniref # Humann database to do the translation search (by default this is by-passed)
```

## Run of the pipeline, indicating the config file with all the details
```sh
docker run --rm \
    -v /path/to/input-directory:/input-directory \
    -v /path/to/output-directory:/output-directory \
    cgenomics/metaline:latest \
    metaline \
        -r kmer_taxonomy \
        -j 16 \
        --configfile /output-directory/mock_whole.json # Indicate where the created config file is
```

**OR test it with dry run only!**

```bash

    -v /path/to/input-directory:/input-directory \
    -v /path/to/output-directory:/output-directory \
    cgenomics/metaline:latest \
    metaline \
        -r kmer_taxonomy \
        -j 16 \
        --configfile /output-directory/mock_whole.json # Indicate where the created config file is
        -n # Dry run
```

The -n option is for a dry run, avoding the execution of any job yet. -j is the number of threads provided to the pipeline. In this specific example, we selected the rule all using the parameter -r. You can use different configs by adding the --configfile parameter but it requires that you comment the configfile argument in the main meTAline.smk.

For further information about the flags, run:
```bash
singularity run --cleanenv metaline.sif metaline-generate-config -h
```
