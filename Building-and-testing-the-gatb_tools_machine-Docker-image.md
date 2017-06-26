# Introduction

This project mostly consists in a Dockerfile to be used to create a single Docker image called "gatb_tools_machine":

* based on a Debian 8 Linux system
* containing GATB-Tools; list of available tools is [here](https://github.com/GATB/gatb-tools-machine/blob/master/README.md)

# Building the "gatb_tools_machine" Docker Image

As stated in the [README.md](https://github.com/GATB/gatb-tools-machine/blob/master/README.md) file of this project:

    # prepare a directory
    cd <some-working-directory>
    # clone this project locally
    git clone https://github.com/GATB/gatb-tools-machine.git
    # enter the project
    cd gatb-tools-machine
    # build the images 
    # (do not forget ending '.': it is part of the docker build command)
    docker build -f Dockerfile -t gatb_tools_machine .

# Test the image

    docker run --rm -i -t gatb_tools_machine -c test

# Display list of available GATB-Tools

    docker run --rm -i -t gatb_tools_machine -c version
