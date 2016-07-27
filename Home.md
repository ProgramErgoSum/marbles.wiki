# Marbles on Ubuntu-VM
This project is aimed at developing the IBM Blockchain demo, [Marbles](https://github.com/IBM-Blockchain/marbles), on an Ubuntu-VM.

## Scope
Currently, the Marbles demo is set to be deployed onto IBM Bluemix. For folks like me, who want to try local installations before pushing it to the cloud, this project aims to set-up a Linux (specifically, Ubuntu-16.04, 64-bit Virtual Machine) environment where one can simulate demo.

## Virtual Machine details
The following are the details of the VM to be built.
* Ubuntu-16.04, 64-bit image based on the desktop `.iso` file from Canonical website.
* Docker engine installed with instructions from [https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04](here).
* Blockchain network installation using the instructions [https://github.com/hyperledger/fabric/blob/master/docs/Setup/Network-setup.md](here).

## Deliverables
The aim of this project is to create a ready-to-use appliance (`.ova` file) that can successfully run the Marbles demo in a local network.

# Current status
As on 27 Jul, the base `.ova` image with the `hyperledger` Docker images for `peer` and `membersrvc` has been uploaded in this repository.