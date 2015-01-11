# Omnia build automation

## Jenkins server

Omnia currently uses the [Jenkins](http://jenkins-ci.org) CI framework to automate building and testing of [`conda` packages](http://www.continuum.io/blog/conda) and tarball distributions of Omnia components.

The master Jenkins installation is http://jenkins.choderalab.org, and is hosted in a special network DMZ at the [Memorial Sloan Kettering Cancer Center](http://mskcc.org) and administered by the Open Systems Group and the [Chodera lab](http://choderalab.org).

### conda package builds of the omnia suite

#### ***`osx` builds***
[ [project page] ](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/) [ [configuration] ](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/configure) [ [last build log] ](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/lastBuild/consoleFull) [![Build Status](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/badge/icon)](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/)

`osx` builds are performed on `macmini.choderalab.org`, a Mac Mini running OS X 10.9.5.  There are plans to move this to a VM to have greater control over the build environment.

#### ***`linux` builds***
[ [project page] ](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/) [ [configuration] ](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/configure) [ [last build log] ](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/lastBuild/consoleFull) [![Build Status](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/badge/icon)](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/)

`linux` builds are performed using a [`vagrant box`](https://www.vagrantup.com) provisioned from [this set of provisioning scripts](https://github.com/omnia-md/virtual-machines/tree/master/linux) within the Omnia [`virtual-machines`](https://github.com/omnia-md/virtual-machines) repo.

#### ***`win` builds***

Windows builds are currently not automated, though there are plans to do this in the near future.  @bas-rustenburg will head up this effort.


### OpenMM tarball builds