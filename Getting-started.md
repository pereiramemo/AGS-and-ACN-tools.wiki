# Getting started

Here we will compute the AGS and AGS in a read metagenomic sample from the [Ocean Sampling Day](https://github.com/MicroB3-IS/osd-analysis/wiki/Guide-to-OSD-2014-data)

# 1. We create the environment to perform the analysis and download and uncompress the data
```
run_ags=/home/memo/workspace/ags_n_acn/docker_dir/ags/run_ags.sh
run_acn=/home/memo/workspace/ags_n_acn/docker_dir/acn/run_acn.sh

run_ags=/path-to-ags-acn-dir/run_ags.sh
run_acn=/path-to-ags-acn-dir/run_ags.sh

mkdir -p ags_acn_example/data
cd ags_acn_example

wget -O  data/osd2.fna.gz \
"https://owncloud.mpi-bremen.de/index.php/s/9Wo51ltM1SqqnGU/download" 

gunzip data/osd2.fna.gz

```
The metagenomic sample we downlaoded contains preprocessed merged pair-end reads, togehter with single-end reads.

# 2. Now we can compute the AGS
In this command we will use threshold of 120bp (i.e., reads shorter than this will not be considered to compute the AGS), save the complementary data, and name the output directory as `osd2_ags_output`.

```
"${run_ags}" data/osd2.fna osd2_ags_output \
  --length 120 \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t
```

The AGS computed has a size of 2.3 Mbs, which is a relatively small AGS, and is expected for a marine surface metagenomes like the OSD2 (sampled from English Channel at one meter depth).

# 3. Once we have computed the AGS, we can compute the ACN.
Important note: Since we are using docker, to run run_acn.sh it is necessary to have the ags output in the same folder as the input metagneome.

```
mv osd2_ags_output/osd2_ags.tsv data
```
Now we can compute the ACN. In this case, we use the defauld stringement criteria (evalue = 1e-15, identity = 85, minimum length = 30).

```
"${run_acn}" data/osd2.fna data/osd2_ags.tsv osd2_acn_output \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t
```

The computed ACN is of 1.4. Again, a realively small value commonly found in marine surface waters.

# 4. Alternatively, assuming we had already predicted the Open Reading Frames (ORFs) in osd2.fna, we could have used these to compute the AGS and save some time.

Let's first download and uncompress a file with the previously predicted ORFs.

```
wget -O  data/osd2.faa.gz \
"https://owncloud.mpi-bremen.de/index.php/s/XhW84fmxjAtnNFL/download"

gunzip data/osd2.faa.gz

```
And now run compute the AGS. Since we are providing the ORFs, the ORFs prediction step will be skiped. Notice that we still have the data/osd2.fna as an input. This latter file is used to compute the total number of base pairs. 

```
"${run_ags}" data/osd2.fna data/osd2.faa osd2_ags_output2 \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t

```

Lastly. assumming that we also have the total number of base pairs, we could have used the following command:

```
"${run_ags}" . data/osd2.faa osd2_ags_output2 \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t \
  --bp_total 255147281

```
Note: Although we are not providing the data/osd2.fna file, we have to use a "." instead. This is becaouse the second file is always mounted into the docker container as the ORFs file.
Note2: Since we are not using a length thresshold here, there is a small difference (3kb) in between both AGS estimations.
Note3: When we provide the ORFs file to compute the AGS, we should not set a length threshold, unless this threshold was used to filter the sequences before the ORF prediction.





