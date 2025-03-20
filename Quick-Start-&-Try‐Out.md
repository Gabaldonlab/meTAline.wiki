## Quick-Start
Quickly test meTAline with very little setup, and have a look at the structure and formats of the output results.

### Requirements (recommended)
// TODO

---

### With Docker

---

### With Singularity
1. Install Singularity (This example is for Ubuntu 24.04)
- Download from [HERE](https://github.com/sylabs/singularity/releases/tag/v4.1.5) the corresponding installation package (_.deb or _.rpm) to your operating system. (E.G.: Ubuntu 24.04 needs the "singularity-ce_4.1.5-noble_amd64.deb" file).
- Install it from the downloaded package. Example command for the above mentioned version:
```bash
sudo apt install ./singularity-ce_4.1.5-noble_amd64.deb
```
- Test if the installation is OK.
```bash
singularity --version
```

2. Clone the meTAline repository
```sh
git clone https://github.com/gabaldonlab/metaline
```
3. Change your working directory for meTAline
```sh
cd metaline
```
4. Download the provided test datasets
```sh
make download-test-datasets
```
    **OR**
```sh
./_scripts/download_test_datasets
```
5. Execute meTAline with the following command:
// TODO

---

## Try-Out
To try the pipeline we provide test mock samples and a selection of external datasets to download:

`test_input` directory:
```sh
tree -L 1 ./test_input/
./test_input/
├── explanation.txt
├── V300091236_L01_100_1.fq.gz
└── V300091236_L01_100_2.fq.gz
```

Download the `test_datasets` directory's datasets by running the following command:

```sh
make download-test-datasets
```

Which translates to:
```sh
./_scripts/download_test_datasets
```

```sh
tree -L 1 ./test_data
test_data
├── chocophlan.v4_alpha.tar.gz
├── grch38_genome.tar.gz
├── minikraken2_v2_8GB_201904.tgz
├── mpa_vJun23_CHOCOPhlAnSGB_202307_marker_info.txt.bz2
├── mpa_vJun23_CHOCOPhlAnSGB_202307.md5
├── mpa_vJun23_CHOCOPhlAnSGB_202307_species.txt.bz2
├── mpa_vJun23_CHOCOPhlAnSGB_202307.tar
└── uniref90_annotated_v4_alpha_ec_filtered.tar.gz
```

An output sample of the pipeline, after running all the rules:
```sh
metaline-test-output/
├── BAM
│   ├── mock.hisat2.bam
│   ├── mock.hisat2.bam.bai
│   └── mock.unmapped.fastq.gz
├── Benchmark
│   ├── 20241108.102621.871345_mock.alignment.benchmark.txt
│   ├── 20241108.102621.871345_mock.biom.benchmark.txt
│   ├── 20241108.102621.871345_mock.concat.benchmark.txt
│   ├── 20241108.102621.871345_mock.extracted_reads.benchmark.txt
│   ├── 20241108.102621.871345_mock.fastqc.benchmark.txt
│   ├── 20241108.102621.871345_mock.krona.benchmark.txt
│   ├── 20241108.102621.871345mock.R_alpha_div.benchmark.txt
│   ├── 20241108.102621.871345mock.R_barplot.benchmark.txt
│   ├── 20241108.102621.871345mock.R_conversion.benchmark.txt
│   ├── 20241108.102621.871345_mock.V300091236_L01_100.trimming.benchmark.txt
│   └── mock.kraken2.benchmark.txt
├── err_out
│   ├── jobnm_11453585.err
│   └── jobnm_11453585.out
├── EXTRACTED_FASTA
│   ├── mock1.fastq
│   ├── mock.1.fastq.gz
│   ├── mock2.fastq
│   └── mock.2.fastq.gz
├── KRAKEN_ASSIGN
│   ├── mock.Kraken2.biom
│   ├── mock.kraken2.report
│   └── mock.kraken2.txt
├── KRONA_HTML
│   ├── mock.html
│   └── mock.krona
├── METAPHLAN4
│   ├── mock
│   │   ├── mock.unmapped_genefamilies.tsv
│   │   ├── mock.unmapped_humann_temp
│   │   │   └── mock.unmapped.log
│   │   ├── mock.unmapped_pathabundance.tsv
│   │   └── mock.unmapped_pathcoverage.tsv
│   ├── mock.bz2
│   ├── mock_profiled.txt
│   ├── mocksam.bz2
│   └── mock.vsc.txt
├── R_ANALYSIS
│   ├── mock_alpha_div.csv
│   ├── mock_Barplot_phyla.jpeg
│   └── mock.rds
├── TRIMMOMATIC
│   ├── mock.1.fastq.gz
│   ├── mock.2.fastq.gz
│   ├── mock_qc
│   │   ├── mock.1_fastqc.html
│   │   ├── mock.1_fastqc.zip
│   │   ├── mock.2_fastqc.html
│   │   └── mock.2_fastqc.zip
│   ├── V300091236_L01_100_1_paired.fq.gz
│   ├── V300091236_L01_100_1_unpaired.fq.gz
│   ├── V300091236_L01_100_2_paired.fq.gz
│   └── V300091236_L01_100_2_unpaired.fq.gz
└── WGS_logs
    ├── 20241108.102621.871345.biom.log
    ├── 20241108.102621.871345.concatenation.log
    ├── 20241108.102621.871345.extracted_reads.log
    ├── 20241108.102621.871345.fastqc.log
    ├── 20241108.102621.871345.illumina_kraken2.log
    ├── 20241108.102621.871345.krona.log
    ├── 20241108.102621.871345_mock.alignment.log
    ├── 20241108.102621.871345_mock.all.rule.log
    ├── 20241108.102621.871345_mock.bam2fasta.log
    ├── 20241108.102621.871345_mock.index_bam.log
    ├── 20241108.102621.871345.R_alpha_div.log
    ├── 20241108.102621.871345.R_barplot.log
    ├── 20241108.102621.871345.R_phyloseq.log
    ├── 20241108.102621.871345.V300091236_L01_100.trimmomatic.log
    └── 20241108.102909.408489.illumina_kraken2.log
```

---
