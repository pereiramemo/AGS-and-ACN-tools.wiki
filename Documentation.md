The run_ags.sh and run_16Sacn.sh scripts to run the docker images, which include all the code, dependencies and data used to compute the Average Genome Size (AGS) and the 16S rRNA gene Average Copy Number (16S-ACN). Given that we are using [docker](https://www.docker.com/), if your user is not in the [docker group](https://docs.docker.com/engine/installation/linux/linux-postinstall/#manage-docker-as-a-non-root-user) in Linux or Mac OS, the run_\*.bash scripts have to be executed with sudo.


### 1. ags.sh

./run_ags.sh . . --help

  Usage: ./ags_compute.bash <options>
  [-h|--help] [-b|-bp_total INT] ][-io|--input_orfs  FILE] [-in|--input_fna FILE]
  [-l|--length INT] [-o|--output_prefix CHAR] [-s|--sample_name CHAR]
  [-scd|--save_completentary_data y|n] [-t|--nslots INT]

-h, --help  print this help
-b, --bp_total total number of base pairs. It will be computed if not given
-io, --input_orfs ORFs fasta file used to annotate the single copy genes
-in, --input_fna  fasta file used to predict ORFs (if no ORFs file is given). This file will be also used to compute read base par number
-l, --length  minimum length used to filter by length
-o, --output_prefix prefix output name (default sample name)
-s, --sample_name sample name (default input file name)
-scd, --save_complementary_data y or n, save data used to compute the average genome size (default y)
-t, --nslots  number of slots (used in uproc) (default 2)

#### Example

#### Output

### 2. 16Sacn.sh

./run_16Sacn.sh . . --help
  Usage: ./ags_compute.bash <options>
  [-h|--help] [-g|--num_gen_eqs NUM] [-i|--input_fasta  FILE] [-id|--identity NUM]
  [-is|--input_smrana FILE] [-e|--evalue NUM] [-nr|--number_of_reads NUM]
  [-l|--length NUM] [-o|--output_prefix CHAR] [-s|--sample_name CHAR]
  [-scd|--save_completentary_data y|n] [-t|--nslots NUM]

-h, --help  print this help
-g, --num_gen_eqs number of genome equivalents
-e, --evalue  maximum evalue to be used in 16S rRNA filtering (default 1e-15)
-i, --input_fasta  fasta file to annotate the 16S genes
-id, --identity minimum identity to be used in 16S rRNA filtering (default 85)
-is, --input_smrna precomputed sortmerna output
-l,--length minimum length to be used in 16S rRNA filtering (default 30)
-nr, --number_of_reads  number of reads (optional: if not given, it  will be computed)
-o, --output_prefix prefix output name (default sample name)
-s, --sample_name sample name (default input file name)
-scd, --save_complementary_data y or n, save data used to compute the average genome size (default y)
-t, --nslots  number of slots (used in sortmerna) (default 2)


#### Example

#### Output