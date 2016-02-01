This is a review of possible distro-agnostic non-root solutions to worflow execution isolation.

The broad idea is to provide Docker-style isolation and reproducibility in places where:

 - we have no way of becoming root, even to install packages or set up containers
 - we don't have write access outside $HOME
 - we don't run a given Distro or kernel version

The main use case for this is on large HPC installations, often running old CentOS or similar, and with limited or no ability for users to install or request installation of new software.

Authors:

 - @kdmurray91
 - @mr-c

Candidates:
-----------
 
 - [PRoot](proot.me)