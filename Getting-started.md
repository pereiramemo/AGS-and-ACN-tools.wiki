Here we will compute the AGS and ACN in a real metagenomic sample of the [Ocean Sampling Day](https://github.com/MicroB3-IS/osd-analysis/wiki/Guide-to-OSD-2014-data).

### 1. Let's create the environment where we will perform the analyses, and download and uncompress the data
```
run_ags=/home/memo/workspace/ags_n_acn/run_ags.sh
run_acn=/home/memo/workspace/ags_n_acn/run_acn.sh

run_ags=/path-to-ags-acn-dir/run_ags.sh
run_acn=/path-to-ags-acn-dir/run_ags.sh

mkdir -p ags_acn_example/data
cd ags_acn_example

wget -O  data/osd2.fna.gz \
"https://github.com/pereiramemo/AGS-and-ACN-tools/raw/master/data/osd2.fna.gz" 

gunzip data/osd2.fna.gz
```
The metagenomic sample we downloaded contains preprocessed merged pair-end and single-end reads.

### 2. Now we can compute the AGS
In this command, we use a threshold of 120bp (i.e., reads shorter than this will not be considered to compute the AGS), save the complementary data, and name the output directory as `osd2_ags_output`.

```
"${run_ags}" data/osd2.fna osd2_ags_output \
  --length 120 \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t
```

The computed AGS has a size of 2.3 Mbs, which is expected for marine surface metagenomes like the OSD2 (sampled from the English Channel at one meter depth).

### 3. Once we computed the AGS, we can compute the ACN.
To compute the ACN, we will have to provide the run_acn.sh script with the file `osd2_ags_output/osd2_ags.tsv`, to get the total Number of Genomes (NGs).
**Important note**: Since we are using docker, it is necessary to have the ags.sh output in the same folder as the input metagenome to run run_acn.sh.

```
mv osd2_ags_output/osd2_ags.tsv data
mv osd2_ags_output/osd2_FBL.fna data
```
Now we can compute the ACN. In this case, we use the default stringent criteria (evalue = 1e-15, identity = 85, minimum length = 30), name the output directory as `osd2_acn_output` and save the complementary data.
```
"${run_acn}" data/osd2_FBL.fna data/osd2_ags.tsv osd2_acn_output2 \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t
```

The computed ACN has a value of 1.34. Again, a relatively small value expected to be observed in marine surface waters.

### 4. Assuming we have already predicted the Open Reading Frames (ORFs) in osd2.fna, we could have used these to compute the AGS and save us some computation time.

Let's first download and uncompress the file with the predicted ORFs.

```
wget -O  data/osd2.faa.gz \
"https://github.com/pereiramemo/AGS-and-ACN-tools/raw/master/data/osd2.faa.gz"

gunzip data/osd2.faa.gz

```
And now compute the AGS. Since we are providing the ORFs file, the ORFs prediction step will be skipped. Notice that we still have the data/osd2.fna as an input. This file is used to compute the total number of base pairs.

```
"${run_ags}" data/osd2.fna data/osd2.faa osd2_ags_output2 \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t

```
Lastly, assuming that we also have the total number of base pairs, we could have used the following command:
```
"${run_ags}" . data/osd2.faa osd2_ags_output2 \
  --sample_name osd2 \
  --verbose t \
  --overwrite t \
  --nslots 4 \
  --save_complementary_data t \
  --bp_total 255147281

```
Note: Although we are not providing the data/osd2.fna file, we have to use a "." instead. This is because the second file is always mounted into the docker container as the ORFs file.  
Note2: Since we are not using the length threshold here (--length 120), there is a small difference (3kb) compared to the previously computed AGS.  
Note3: When we provide an ORFs file, we should not set a length threshold, unless this threshold was used to filter the metagenome sequences before predicting the ORFs.





