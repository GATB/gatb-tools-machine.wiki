## Introduction 

Originally, the GATB-Tools-Machine Docker container was made using a Debian 8 (Jessie) Linux base. Such a base container sizes 128 Mb... can we do better to reduce the overall size of the GATB-Tools Machine?

## Alpine Linux 

The solution we setup relies on the use of an [Alpine Linux](https://alpinelinux.org) 3.6 micro-distribution that only weights 4 Mb. To that, we have to add some libraries required to run GATB softwares, but the "ready-to-run" GATB-Tools Alpine based container sizes... 22 Mb.

## Our implementation

Actually, we build the Alpine based GATB-Tools machine in two steps:

1. first, we have an [Alpine Docker Container used as a c/c++ compiler](https://github.com/GATB/gatb-tools-machine/blob/master/Dockerfile.alpine-compiler); using this one, we only generates the GATB-Tool softwares ;
2. then, we have a second [Alpine Docker Container used as an execution machine](https://github.com/GATB/gatb-tools-machine/blob/master/Dockerfile.alpine2): it only contains the required libraries needed for all GATB-Tools that are embedded to the final GATB-Tools machine. It is worth noting that we have to include two huge packages: R and Python (dependencies for Simka and DSK).

You can review the two above links to read more about the setting up of these two Docker containers relying on Alpine Linux.