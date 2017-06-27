## What is GoDocker?

[GoDocker](http://www.genouest.org/godocker/) is a front-end to execute Docker containers on the [Genouest](http://www.genouest.org) bioinformatics platform. 

An account is required to access this service.

## Running gatb-core-machine jobs on GoDocker

In the following sections we illustrate the use of 'simka' tool. Of course, you can adapt the procedure to any other GATB-Tools available within the gatb-core-machine Docker container.

## Tutorial: how to prepare a Simka job?

### Prepare some data

We need some data before running a Simka job (or any other GATB-Tools). 

In this tutorial, we simply use sample data set provided with this gatb-tools-machine project, as follows:

```
ssh <your-login>@genouest...
qrsh
cd /omaha-beach/<your-login>
git clone https://github.com/GATB/gatb-tools-machine.git
cd gatb-tools-machine
mkdir tmp
```

### Setup a Simka job

* Log in to the GoDocker platform [here](https://godocker.genouest.org/) using your GenOuest credentials
* Click on ```Create Job``` (top-left toolbar)
* Then fill in the new job as follows:
  * Name: ```simka``` *(adapt to your needs)*
  * Description: ```simka job``` *(adapt to your needs)*
  * Tags *(leave empty)*
  * Projects *(leave value to 'default')*
  * Container image: ```pgdurand56/gatb_tools_machine100``` *(see ```Comment 1``` below)*
  * Command: *(see ```Comment 2``` below)*
  * CPU: ```4```
  * GPU: *(leave value to '0')*
  * RAM: ```8```
  * Mount volumes: select ```home``` and/or ```omaha```  *(see ```Comment 2``` below)*
  * Advanced options: *(do not modify)*
* Click on [Submit]

### Comment 1: the Docker Image pgdurand56/gatb_tools_machine100

In this tutorial you'll use the [pgdurand56/gatb_tools_machine100](https://hub.docker.com/r/pgdurand56/gatb_tools_machine100/) Docker Image: this is an official gatb-tools-machine 1.0.0 runtime made by Genscale team member. If you want to use your own, see below.

### Comment 2: the Simka command to use

In order to use Simka with gatb-tools-machine Docker container, you'll have to know that:

* GoDocker won't use the default entrypoint defined in [Dockerfile](https://github.com/GATB/gatb-tools-machine/blob/master/Dockerfile). As a consequence, you do no start Simka on GoDocker as you do on the command-line.
* GoDocker enables you to access YOUR data located either in your *home directory* or in the *Omaha* storage on Genocluster machine 

#### Start a Simka data processing Job

So, here is an example of a script to use while setting up a Simka job for GoDocker:

```
#!/bin/bash
export DATA_DIR=/omaha-beach/<your-login>/gatb-tools-machine/data/simka
export TMP_DIR=/omaha-beach/<your-login>/gatb-tools-machine/tmp

/opt/run-tool.sh -c simka -- -in $DATA_DIR/simka_input.txt -out $TMP_DIR/simka_results/ -out-tmp $TMP_DIR/simka_temp_output
```

Simply adapt paths to your needs. If you want to use data located in your home, use $GODOCKER\_HOME variable instead of '/omaha-beach'.

In this script, please DO NOT modify path: ```/opt/run-tool.sh```. It targets the gatb-tools-machine's program located within gatb-tools-machine Docker container that is used to start a GATB-Tools software.

# Making your own gatb-tools-machine image for GoDocker

On your local computer:

    [1] cd /tmp
        git clone https://github.com/GATB/gatb-tools-machine.git
        git checkout v1.0.0 #optional
    [2] cd gatb-tools-machine
        docker build -f Dockerfile -t gatb_tools_machine .
    [3] docker login -u <login> -p <pswd>
          (e.g. docker login -u pgdurand56 -p xxxx)
    [4] docker tag <imgID> <login>/<image_name>
          (e.g. docker tag 2520e066828a pgdurand56/gatb_tools_machine100)
    [5] docker push <image_name>
          (e.g. docker push pgdurand56/gatb_tools_machine100)

Steps are as follows:

    [1] get a copy of gatb-tools-machine project; 
        optional: get an official release (git checkout ...)
    [2] build the Docker image
    [3] login to your DockerHub account
    [4] give a name to your gatb-tools-machine Docker Image 
        suitable for DockerHub publication
    [5] push the image to DockerHub

Now, on GoDocker use "\<login>/\<container_name>" (e.g. pgdurand56/gatb_tools_machine100) to access your own gatb_tools_machine Image.
