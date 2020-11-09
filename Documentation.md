The run_ags.sh and run_acn.sh scripts run the docker images, which include all the code, dependencies, and data used to compute the Average Genome Size (AGS) and the 16S rRNA gene Average Copy Number (ACN). Given that we are using [docker](https://www.docker.com/) if your computer user is not in the [docker group](https://docs.docker.com/engine/installation/linux/linux-postinstall/#manage-docker-as-a-non-root-user) in Linux or Mac OS, the run_\*.bash scripts have to be executed with sudo.


### 1. ags.sh
```
See run_ags.sh . . . --help
Usage: ./run_ags.sh <input fna> <input orfs> <output directory> <options>

--help                          print this help
--bp_total NUM                  total number of base pairs. It will be computed if not given
--max_length NUM                maximum length used to trim reads (from the 3' end)
--min_length NUM                minimum length used to filter reads by length
--nslots NUM                    number of slots (used in BBDuk, UProC, and FragGeneScanPlusPlus) (default 2)
--output_prefix CHAR            prefix output name (default sample name)
--overwrite t|f                 overwrite current directory (default f)
--sample_name                   sample name (default input file name)
--save_complementary_data t|f   save data used to compute the average genome size (default f)
--train_file_name CHAR          file name containing the model parameters (used in FragGeneScanPlusPlus) (default illumina_5)
--verbose t|f                   run verbosely (default f)

<input orfs>: ORFs fasta file used to annotate the single-copy genes
<input fna>: Fasta file used to predict ORFs (if no ORFs file is given); This file will be also used to compute the total number of base pairs

```

#### Example
```
./run_ags.sh example.fna ags_output \
  --min_length 100 \
  --sample_name example \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t
```
#### Output

ags.sh creates the `ags_output` directory, where we will find the following files:

- **example_ags.tsv**: File with the AGS and number of genomes (NGs) and total number of base pairs (BPs).
- **example_orfs.faa**: Fasta file with ORF predicted (amino acid) sequences.
- **example_uout.csv**: UProC output with the columns sequence number (starting from 1), sequence header, sequence length, predicted protein, classification score (Complementary data: saved only when the flag `--save_complementary_data t` is used).
- **example_FBL.fna**: input fna file with filtered and/or trimmed reads (Complementary data).
- **example_single_cogs_count.tsv**: Count of BPs classified into the 35 single copy genes (Complementary data).

#### Note:
The input file names to run FragGeneScanPlusPlus (i.e., using --train_file_name) are: 
```
[sanger_5] for Sanger sequencing reads with about 0.5% error rate
[sanger_10] for Sanger sequencing reads with about 1% error rate
[454_5] for 454 pyrosequencing reads with about 0.5% error rate
[454_10] for 454 pyrosequencing reads with about 1% error rate
[454_30] for 454 pyrosequencing reads with about 3% error rate
[illumina_1] for Illumina sequencing reads with about 0.1% error rate
[illumina_5] for Illumina sequencing reads with about 0.5% error rate
[illumina_10] for Illumina sequencing reads with about 1% error rate
```
(taken from the instructions of [FragGeneScanPlusPlus](https://github.com/unipept/FragGeneScanPlusPlus))

### 2. acn.sh
```
See run_acn.sh . . . --help
Usage: ./run_acn.sh <input fna> <ags tsv> <input smrana> <output directory> <options>
 
--help                          print this help
--evalue NUM                    e-value to be used in 16S rRNA filtering (default 1e-15)
--min_identity NUM              minimum identity to be used in 16S rRNA filtering (default 85)
--min_length NUM                minimum length to be used in 16S rRNA filtering (default 30)
--length_ssu NUM                16S rRNA reference length (default E. cloi: 1542bp)
--nslots NUM                    number of slots (used in SortMeRNA) (default 2)
--output_prefix CHAR            prefix output name (default sample name)
--overwrite t|f                 overwrite current directory (default f)
--sample_name CHAR              sample name (default input file name)
--save_complementary_data t|f   save data used to compute the average genome size (default f)
--smrna_mem NUM                 Mbytes used to load reads into memory (used in SortMeRNA) (default 1024; maximum 4096)
--verbose t|f                   run verbosely (default f)

<input smrna>: precomputed sortmerna blast output
<ags tsv>: ags.sh output (used to parse the NGs)
<input fasta>: fasta file to annotate the 16S rRNA genes (optional)
```

#### Example
```
./run_acn.sh example.fna example_ags.tsv acn_output \
  --sample_name example \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t
```
#### Output

In the `acn_output` directory we will find:

- **example_acn.tsv**: file with the sample name and ACN.
- **example_smrna.blast**: SortMeRNA output (blast format) (Complementary data: saved only when the flag `--save_complementary_data t` is used).
- **example_smrna.log**: SortMeRNA log (Complementary data).
- **example_smrna.fasta**: Identified 16S rRNA gene sequences (Complementary data).

#### Note:
SortMeRNA is executed with low stringent criteria (i.e., evalue <= 1e-1), and the filtering to compute the 16S rRNA gene coverage (based on the --evalue, --min_identity, and --min_length flags) is performed on its blast output file. Thus, SortMeRNA output files may contain other sequences besides the ones used to compute the ACN. The rationale behind this is to be able to reuse the SortMeRNA output to test different parameters.



