## Introduction 

Originally, the GATB-Tools-Machine Docker container was made using a [Debian 8 (Jessie) Linux base](https://github.com/GATB/gatb-tools-machine/blob/master/Dockerfile). Such a base container sizes 128 Mb... can we do better to reduce the overall size of the GATB-Tools Machine?

## Alpine Linux 

The solution we setup relies on the use of an [Alpine Linux](https://alpinelinux.org) 3.6 micro-distribution that only weights 4 Mb. To that, we have to add some libraries required to run GATB softwares, but the "ready-to-run" GATB-Tools Alpine based container sizes... 20 Mb.

A first use of Linux Alpine was made [by using directly](https://github.com/GATB/gatb-tools-machine/blob/master/Dockerfile.alpine) GATB-Tool binaries as they are built by Genscale Team using gcc/g++ compiler on a Debian Linux (_e.g._ [here](https://ci.inria.fr/gatb-core/view/DiscoSnp/job/tool-discosnp-release-debian/) is the Jenkins task doing that for the DiscoSnp Tool). 

However, this solution was not entirely satisfactory as the execution of these binaries on an Alpine system produces warning messages regarding std c/c++ librairies. Instead of trying to solve this issue we choose another approach: compiling the source codes of GATB-Tools using an Alpine based (_i.e._ musl libc) compiling machine.

## Our implementation

Actually, we build the Alpine based GATB-Tools machine in two steps:

1. first, we have an [Alpine Docker Container used as a c/c++ compiler](https://github.com/GATB/gatb-tools-machine/blob/master/Dockerfile.alpine-compiler); using this one, we only generates the GATB-Tool softwares ;
2. then, we have a second [Alpine Docker Container used as an execution machine](https://github.com/GATB/gatb-tools-machine/blob/master/Dockerfile.alpine2): it only contains the required libraries needed for all GATB-Tools that are embedded into the final GATB-Tools machine. 

However, our final Alpine based GATB-Tools machine is a little bigger, because we still have to include two huge packages: R and Python (dependencies for Simka and DSK tools), sizing ~140Mb together.

You can review the two above links to read more about the setting up of these two Docker containers relying on Alpine Linux.