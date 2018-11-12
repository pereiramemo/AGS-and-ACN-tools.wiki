## 1. Introduction
In this workflow, we will simulate a series of metagenomes based on reference taxonomic compostions, taken from real microbial communitites.

## 2. Requirements
We will use the following tools:

[BBMap](https://sourceforge.net/projects/bbmap/)  
[VSEARCH](https://github.com/torognes/vsearch)  
[EMBOSS](http://emboss.sourceforge.net/)  
[MetaSim](https://ab.inf.uni-tuebingen.de/software/metasim)  

## 3. Prepare environment

Let\'s, first of all, create the folders where we will store the data and results.
```
# make folders

mkdir data_simulation/abundance_tables
mkdir data_simulation/metagenomes
mkdir data_simulation/ref_genomes

```
And then define the variables with path to the programs we will use. Notice that you will have to substitute \"path_to\" with your actual path.

```
# define tools variables
NSLOTS="40"

r_interpreter="/path_to/R"
metasim="/path_to/MetaSim"
reformat="/path_to/bbmap/reformat.sh"
vsearch="/path_to/vsearch"
```

## 4. Download complete genomes

To create a synthetic metagenome, it is first necessary to construct a database of reference genomes from which to sample. To do this, we will download all complete genomes of the OM-RGC from the [GenBank database](https://www.ncbi.nlm.nih.gov/genbank/), following an approach similar to [this](https://www.ncbi.nlm.nih.gov/genome/doc/ftpfaq/#allcomplete).

[Here](files/OM_reference_genomes_proka.csv) we have the OM-RGC taxonomy table and [here](ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/assembly_summary.txt) the assembly_summary.txt table from [NCBI](https://www.ncbi.nlm.nih.gov/). We will download these with wget and store them in the tables folder.

```
wget --directory-prefix=tables \
https://github.com/pereiramemo/BiG-MEx/wiki/files/OM_reference_genomes_proka.csv
wget --directory-prefix=tables \
ftp://ftp.ncbi.nlm.nih.gov/genomes/refseq/bacteria/assembly_summary.txt

```
In the following code, we will parse the assembly_summary.txt table to extract the URLs of the OM-RGC complete genomes using awk and egrep. Then, we will use wget once again to download the sequence data.

```
ASSEM_SUMM="tables/assembly_summary.txt"
ASSEM_SUMM_REDU="tables/assembly_summary_redu.txt"
TAXA_QUERIES="tables/OM_reference_genomes_proka.csv"
TAXA_QUERIES_NAMES="tables/OM_reference_genomes_proka_names.csv"
URLS="tables/OM_reference_genomes_proka_urls.csv"

# format assembly_summary.txt table
awk 'BEGIN {FS="\t"; OFS="\t" } {
  if ( $12=="Complete Genome" && $11=="latest" ) {
    file = $20
    sub(".*/","",file)
    print $8,$20"/"file"_genomic.fna.gz";
  }
}' "${ASSEM_SUMM}" > "${ASSEM_SUMM_REDU}"


# format OM_reference_genomes_proka.csv table
awk 'BEGIN {FS="\t" } {
  if ( NR > 1 ) {
    print $8
  }
}' "${TAXA_QUERIES}" > "${TAXA_QUERIES_NAMES}"

# extract urls
egrep -w -f "${TAXA_QUERIES_NAMES}" "${ASSEM_SUMM_REDU}" | \
cut -f2 > "${URLS}"

# downlaod the data.
wget \
--tries=2 \
--directory-prefix=ref_genomes \
--timeout=120 \
-i "${URLS}"

```

## 5. Define community abundance profiles

Before simulating the metagenomes, we have to define a community abundance profile for each metagenome (.mprf files). In this task, we will randomly select between 20 and 80 genomes from the reference database, and assign the genome abundances by sampling from a lognormal distribution with mean 1 and standard deviation of 0.5. It should be noted, that the abundance profiles for MetaSim must specify the abundance of the sequences present in the genomes (i.e. chromosomes and plasmids). For this, we will equally divide a genome abundance into their constituent sequences.

You can change the parameters used here, if you consider other values would be more appropriate in your case.

```

# we will create a table mapping the genome names to the sequence headers
# and use it in the R script to assign the abundance to each sequence

REF_GENOMES_LIST="tables/ref_genome2headers.list"

# uncompress
gunzip ref_genomes/*.gz

egrep ">" ref_genomes/*.fna | \
sed "s/^ref_genomes\/\(.*.fna\):>\(.*$\)/\1\t\2/" > "${REF_GENOMES_LIST}"


# randomly define abundances
"${r_interpreter}" --vanilla --slave <<RSCRIPT

library("dplyr")

GENOME2HEADER <- read.csv("${REF_GENOMES_LIST}", header = F, sep = "\t", stringsAsFactors = F )
colnames(GENOME2HEADER) <- c("genomes","header")
GENOMES <- unique(GENOME2HEADER[,1])

TABLE <- list()
for ( i in c(1:100) ) {

  set.seed(i)
  RICH <- sample(x = 20:80, size = 1, replace = F)

  set.seed(i)
  GENOME_SUBSAMP_i <- sample(x = 1:length(GENOMES), size = RICH, replace = F)
  GENOME_SUBSAMP <- GENOMES[GENOME_SUBSAMP_i]

  set.seed(i)
  ABUND <- rlnorm(n = RICH , meanlog = 1, sdlog = 0.5 )
  ABUND <- ABUND/sum(ABUND)

  GENOME2ABUND <- data.frame(genomes = GENOME_SUBSAMP, abund = ABUND, stringsAsFactors = F)
  GENOME2HEADER2ABUND <- left_join(GENOME2ABUND, GENOME2HEADER, by = "genomes")

  HEADER2ABUND <- GENOME2HEADER2ABUND %>%
  group_by(genomes) %>%
  mutate( abund2 = (abund/length(genomes)*1000000 ) %>% round() ) %>%
  ungroup() %>%
  cbind(name = "name") %>%
  select(abund2,name,header)

  f <- paste( "abundance_tables/sim_meta_omgrc-", i, ".mprf", sep = "")
  write.table(file = f,x = HEADER2ABUND, quote = T, sep = "\t", row.names = F,
              col.names = F)

}

RSCRIPT

# a formatting detail
sed -i "s/\"name\"/name/"  abundance_tables/*.mprf

```
## 6. Metagenome simulation

Once we have the reference database of complete genomes and the community abundance profiles, we can start the simulations. Each metagenome will be composed of two million mate pair reads of 101bp, with a substitution rate increasing constantly throughout the reads from 1x10-4 to 9.9x10-2. With these parameters, we aim to simulate the short read sequences generated by Illumina HiSeq 2000.


We will use [MetaSim](https://ab.inf.uni-tuebingen.de/software/metasim) to simulate the metagenomes. Although, there are other tools that could be used for this (i.e. [GemSim](https://sourceforge.net/projects/gemsim/), [BEAR](https://github.com/sej917/BEAR) and [NeSSM](cbb.sjtu.edu.cn/~ccwei/pub/software/NeSSM.php)) we found MetaSim was the most reliable, faster, easy to use and easy to install.

[Here](files/error_model.mconf) you can download the error_model.mcon and [here](files/insert_size.txt) insert_size.txt tables needed for the simulation.


Again, feel free to change the parameters if you consider other values would be more appropriate.

```

PROFILES=$(ls abundance_tables/*.mprf )
ERROR_MODEL="tables/error_model.mconf"
INSERT_SIZE="tables/insert_size.txt"

# load reference sequences
"${metasim}" cmd --add-files ref_genomes/*.fna

# run simulations
echo "${PROFILES}" | \
while read P; do

  "${metasim}" cmd \
    --empirical \
    --empirical-cfg "${ERROR_MODEL}" \
    --empirical-clones "${INSERT_SIZE}" \
    --reads 2000000 \
    --threads "${NSLOTS}" \
    --empirical-pe-probability 1 \
    --output-dir metagenomes \
    "${P}";

done

```
Although [MetaSim](https://ab.inf.uni-tuebingen.de/software/metasim) is quite convenient, we will have to add the sequence quality scores "manually".
```
# compute quality scores from error probabilities
QUAL_SCORE=$( awk 'NR > 2 { Q = -10*(log($1)/log(10));
                   printf("%.0f%s", Q," ")} \
              END { printf "\n" }' "${ERROR_MODEL}" )



echo "${PROFILES}" | \
while read P; do

  PREFIX=metagenomes/$( basename "${P}" .mprf );

  # linearize fasta
  awk 'NR==1 {print ; next} \
  {printf /^>/ ? "\n"$0"\n" : $1} \
  END {printf "\n"}' "${PREFIX}"-Empirical.fna >  "${PREFIX}"_interleaved.fna

  # creat .qual file
  awk -v Q="${QUAL_SCORE}" \
  '$1 ~ />/ { printf "%s\n%s\n", $0,Q } ' \
  "${PREFIX}"_interleaved.fna > "${PREFIX}".qual

  # add quality scores
  "${reformat}" \
  in="${PREFIX}"_interleaved.fna \
  int=t \
  overwrite=t \
  qfin="${PREFIX}".qual \
  out="${PREFIX}".fq

  # clean
  rm "${PREFIX}"_interleaved.fna \
     "${PREFIX}"-Empirical.fna \
     "${PREFIX}".qual
done

```

Once we have the fastq files, we split them into the R1 and R2 files and merge these two.

```

echo "${PROFILES}" | \
while read P; do

  PREFIX=metagenomes/$( basename "${P}" .mprf );

  # split into R1 and R2
  cat "${PREFIX}".fq | paste - - - - - - - - | \
  tee >(cut -f 1-4 | tr "\t" "\n" > "${PREFIX}"_R1.fq ) | \
  cut -f 5-8 | sed "s/^\(@r[0-9]\+\)\.2/\1.1/" | tr "\t" "\n" > \
  "${PREFIX}"_R2.fq

  # merge 
  "${vsearch}" \
  --threads "${NSLOTS}" \
  --fastq_mergepairs "${PREFIX}"_R1.fq  \
  --reverse "${PREFIX}"_R2.fq  \
  --fastaout "${PREFIX}"_merged.fasta \
  --fastaout_notmerged_fwd "${PREFIX}"_not_merged_R1.fasta \
  --fastaout_notmerged_rev "${PREFIX}"_not_merged_R2.fasta

  # concat
  cat "${PREFIX}"_merged.fasta \
      "${PREFIX}"_not_merged_R1.fasta \
      "${PREFIX}"_not_merged_R2.fasta > "${PREFIX}"_workable.fasta

  # clean
   rm "${PREFIX}".fq \
      "${PREFIX}"_merged.fasta \
      "${PREFIX}"_not_merged_R1.fasta \
      "${PREFIX}"_not_merged_R2.fasta

done

```

We have the simulations!!! For each metagenome, we have the R1 and R2 fastq files, and the workable fasta file with the merged reads plus the reads that failed get merged (these should represent a very low percentage).
