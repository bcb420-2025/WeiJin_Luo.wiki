## Objective
Create my own docker image and create a simple R script to calculate fold change

Time estimated: 1 h 

Time taken 2 h 

Date started: 2025-01-13 

Date completed: 2025-01-13


## Progress
# Creating my own docker image based on https://hub.docker.com/r/risserlin/bcb420-base-image/tags
Firstly I pulled the course docker image using this command

```bash 
docker pull risserlin/bcb420-base-image:winter2025-arm64
```

I then created the `Dockerfile` and added the instructions to add the additional libraries and the base image to use. This file can be found in my repo

Next I created my own docker image using this command
```bash
docker build -t wei-bcb420-docker-image .
```
<img width="1199" alt="Screenshot 2025-01-13 at 10 14 52 PM" src="https://github.com/user-attachments/assets/16ebc110-73b9-4e77-8e3e-5891e7e7f437" />

I then ran the container with this command which allowed me to access the container from my browser
```bash
docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  wei-bcb420-docker-image
```

I was then able to create my R notebook to create the matrix and compute the fold changes and here is the output I got:
![Screenshot 2025-01-13 at 10 56 49 PM](https://github.com/user-attachments/assets/1fa5ebec-45e9-4427-82e6-5c6b0d23b655)

{{CC-BY}}

