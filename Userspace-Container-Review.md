This is a review of possible distro-agnostic non-root solutions to workflow execution isolation.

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
 
### [PRoot](proot.me)

Proot is a userspace implementation of chroot and associated tools. It allows purely-userspace chroot-ing into a pre-build root dir, e.g. one created using `fakeroot debootstrap`.

There is also Heng Li's [proot.pl](https://github.com/lh3/proot-wrapper/blob/master/proot.pl), which wraps some parts of the process nicely (e.g. things like sanitizing PATH).



### [Fakechroot](https://github.com/dex4er/fakechroot)

And we go down the rabbit hole....

Fakechroot allows one to use chroot with fakeroot.

As a normal user one can do:

   fakechroot fakeroot debootstrap sid /tmp/rootfs


CWL Usage
---------

The overall picture would involve a drop-in replacement for a dockerised tool container based upon userspace containers on systems where these are either forbidden, or impractical. I envision implementing a pythonic wrapper to one of these systems, and wrapping this within cwltool.