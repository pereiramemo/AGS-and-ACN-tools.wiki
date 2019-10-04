Here we will compute the AGS and ACN in a real metagenomic sample of the [TARA Oceans dataset](http://ocean-microbiome.embl.de/companion.html).

### 1. Let's create the environment where we will perform the analyses, and download and uncompress the data
In this example, we are going to use the metagenomic sample TARA_023_SRF_0.22-1.6. To make things easy and quick, this sample has already been preprocessed and randomly subsampled to two million reads.
```
run_ags=/path-to-ags-acn-dir/run_ags.sh
run_acn=/path-to-ags-acn-dir/run_acn.sh

mkdir -p ags_acn_example/data
cd ags_acn_example

wget -O  data/TARA_023_SRF_redu2M.fna.gz \
"https://github.com/pereiramemo/shared_data/raw/master/sequence_data/TARA_023_SRF_redu2M.fna.gz" 

gunzip data/TARA_023_SRF_redu2M.fna.gz
```

### 2. Now we can compute the AGS
In this command, we will use a threshold of 100 bp (i.e., reads shorter than this will not be considered to compute the AGS), save the complementary data, and name the output directory as `tara_023_srf_ags_output`.

```
"${run_ags}" data/TARA_023_SRF_redu2M.fna tara_023_srf_ags_output \
  --min_length 100 \
  --sample_name tara_023_srf \
  --verbose t \
  --overwrite t \
  --nslots 2 \
  --save_complementary_data t
```

The computed AGS has a size of 2.05 Mbs, which is expected for marine surface metagenomes like this (sampled from the Mediterranean Sea at five meters depth).

### 3. Once we computed the AGS, we can compute the ACN.
Here, we will provide the run_acn.sh script with the file `tara_023_srf_ags_output/tara_023_srf_ags.tsv`, to get the total Number of Genomes (NGs).
Also, we will name the output directory as `tara_023_srf_acn_output`, save the complementary data, and filter the 16S rRNA gene sequences with the following stringent criteria: evalue = 1e-10, identity = 80, minimum length = 30.  

Note1: Although changing the stringent criteria might change the actual ACN by a few centesimal points, using a high or low stringent criteria for comparative purposes will very likely produce the same results (as long as all metagenomes are processed using the same stringent criteria).  
**Note2 (very important)**: Since we are using docker, it is necessary to have all the input data to run the run_acn.sh script in the same directory.

```
"${run_acn}" \
  tara_023_srf_ags_output/tara_023_srf_FBL.fna \
  tara_023_srf_ags_output/tara_023_srf_ags.tsv \
  tara_023_srf_acn_output \
  --sample_name tara_023_srf \
  --evalue 1e-10 \
  --min_identity 80 \
  --min_length 30 \
  --verbose t \
  --overwrite t \
  --nslots 2 \
  --save_complementary_data t
```

The computed ACN has a value of 1.67. Again, a relatively small value expected to be observed in marine surface waters.

### 4. Assuming we have already predicted the Open Reading Frames (ORFs) in the TARA_023_SRF metagenome, we could have used these to compute the AGS and save us some computation time.

Let's first download and uncompress the ORFs file.

```
wget -O  data/TARA_023_SRF_redu2M.faa.gz \
"https://github.com/pereiramemo/shared_data/raw/master/sequence_data/TARA_023_SRF_redu2M.faa.gz"

gunzip data/TARA_023_SRF_redu2M.faa.gz
```
And now we will compute the AGS. Since we are providing the ORFs file, the ORFs prediction step will be skipped. Notice that we still have the `data/TARA_023_SRF_redu2M.fna` as an input. This file is used to compute the total number of base pairs.

```
"${run_ags}" \
  data/TARA_023_SRF_redu2M.fna \
  data/TARA_023_SRF_redu2M.faa \
  tara_023_srf_ags_output2 \
  --sample_name tara_023_srf \
  --verbose t \
  --overwrite t \
  --nslots 2 \
  --save_complementary_data t
```
Lastly, assuming that we also have the total number of base pairs (in this case we can get it from the `tara_023_srf_ags_output2/tara_023_srf_ags.tsv` file), we could have used the following command:
```
"${run_ags}" \
  data/. \
  data/TARA_023_SRF_redu2M.faa \
  tara_023_srf_ags_output3 \
  --sample_name tara_023_srf \
  --verbose t \
  --overwrite t \
  --nslots 2 \
  --save_complementary_data t \
  --bp_total 305950666
```
Note3: Although we are not providing the `data/TARA_023_SRF_redu2M.fna file`, we have to use `data/.` instead. This is because the second file is always mounted into the docker container as the ORFs file.  
Note4: Since we are not using the length threshold here (`--min_length 100`), there is a small difference (~51kbp (i.e., 2.5%)) compared to the previously computed AGS.  
Note5: When we provide an ORFs file, we should not set a length threshold, unless this threshold was used to filter the metagenome sequences before predicting the ORFs.
