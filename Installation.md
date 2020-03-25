ags.sh and acn.sh tools are packed in two different docker images: 
1. epereira/ags
2. epereira/acn 

Before running any of these tools, it is necessary to install [docker](https://www.docker.com/).

Then just clone the GitHub repository:
```
git clone https://github.com/pereiramemo/AGS-and-ACN-tools.git
```

Both images are in [dockerhub](https://hub.docker.com/) and will be downloaded automatically the first time you run the run_*.sh scripts. Downloading the first image (epereira/ags) may take a few minutes (depending on your internet speed connection), since it contains an [UProC](http://uproc.gobics.de/) database of single copy genes.

If you are updating a previous version, it is recommended to remove the old images and do a fresh download:
```
docker rmi $(docker  images -q  epereira/ags)
docker rmi $(docker  images -q  epereira/acn)
```
Then, just run the run_ags.sh and run_acn.sh scripts and the images will be downloaded from scratch :)
