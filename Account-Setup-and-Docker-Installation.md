## Objective
Account Setup and Docker installation

Time estimated: 1 h 

Time taken 1 h 

Date started: 2025-01-09 

Date completed: 2025-01-10 


## Progress
I recently upgraded my computer to a new M series Macbook, so I had to reinstall R, RStudio and git. The installation wasn't too difficult as I followed the steps in https://bcb420-2025.github.io/R_basics/r_install.html. I followed the docker installation steps outlined in https://bcb420-2025.github.io/R_basics/r_install.html#docker and the docker lecture slides. 

I ran the following command to run the docker container, note the -arm64 for apple silicon macs
```bash
docker run -e PASSWORD=changeit --rm \
  -v ${PWD}:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025-arm64
```

I then got the following output to the terminal:
```bash
weijinluo@Weis-MacBook-Pro bcb420_code % docker run -e PASSWORD=changeit --rm \
  -v ${PWD}:/home/rstudio/projects \
  -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025-arm64
Unable to find image 'risserlin/bcb420-base-image:winter2025-arm64' locally
winter2025-arm64: Pulling from risserlin/bcb420-base-image
9ee6bfe58775: Download complete 
0f7906515e93: Download complete 
290821724b21: Already exists 
30f52d7fbe0b: Download complete 
36b2aee4e980: Already exists 
ae7ddf798c0e: Already exists 
2a532d0e6beb: Already exists 
14f9cc122a80: Already exists 
8b025fbdedc3: Download complete 
3063c6ebd52c: Already exists 
6a267699d2c3: Download complete 
9b10a938e284: Download complete 
bf10179588d5: Download complete 
b02a6757a13b: Download complete 
79b4e2ecc4ae: Download complete 
823c41e6fbe4: Download complete 
32c3235f912b: Download complete 
68f80adfdb46: Download complete 
461dc934c656: Already exists 
cd68ef927707: Download complete 
3c6345995a28: Download complete 
65c4c4bd901b: Download complete 
e2da43153fc5: Download complete 
35773f098cf2: Download complete 
c56be56146bb: Already exists 
9730110bfc95: Download complete 
45762f5bcd7c: Download complete 
Digest: sha256:0347c363dd3456af98ab7e115d2702b47c164b83e73f8e1543fd1354cd3dbd5a
Status: Downloaded newer image for risserlin/bcb420-base-image:winter2025-arm64
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] 01_set_env: executing... 
skipping /var/run/s6/container_environment/HOME
skipping /var/run/s6/container_environment/PASSWORD
skipping /var/run/s6/container_environment/RSTUDIO_VERSION
[cont-init.d] 01_set_env: exited 0.
[cont-init.d] 02_userconf: executing... 
[cont-init.d] 02_userconf: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
```

Once this was done I was able to go to `http://localhost:8787/` sign in and create new R files which would then be reflected in the bcb420_code directory 

{{CC-BY}}
