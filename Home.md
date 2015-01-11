# Omnia build automation

## Jenkins server

Omnia currently uses the [Jenkins](http://jenkins-ci.org) CI framework to automate building and testing of [`conda` packages](http://www.continuum.io/blog/conda) and tarball distributions of Omnia components.

The master Jenkins installation is http://jenkins.choderalab.org, and is hosted in a special network DMZ at the [Memorial Sloan Kettering Cancer Center](http://mskcc.org) and administered by the Open Systems Group and the [Chodera lab](http://choderalab.org).

### conda package builds of the omnia suite

#### ***`osx` builds***
[ [project page] ](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/) [ [configuration] ](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/configure) [ [last build log] ](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/lastBuild/consoleFull) [![Build Status](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/badge/icon)](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/)

`osx` builds are performed on `macmini.choderalab.org`, a Mac Mini running OS X 10.9.5.  There are plans to move this to a VM to have greater control over the build environment.

Builds are triggered whenever a commit is pushed to the [`conda-recipes`](http://github.com/omnia-md/conda-recipes) repo.  The repo is polled every five minutes for changes.

Roughly, the build proceeds as:
* Create a fresh [`miniconda`](http://conda.pydata.org/miniconda.html) installation
* Ensure that the only `conda` channel present is https://conda.binstar.org/omnia
```bash
rm -f ~/.condarc # this is checked for channels
conda config --add channels http://conda.binstar.org/omnia # add omnia channel
```
* Install some necessary packages for the build:
```bash
conda install --yes --quiet conda-build jinja2 binstar pip
```
* Check out conda recipes
* Attempt to build conda recipes, checking to not rebuild packages already present
```
cd conda-recipes ; ./conda-build-all --check-against omnia ./*
```
* Upload built packages to the [`omnia` binstar channel](http://binstar.org/omnia)
```
binstar --quiet -t $BINSTAR_TOKEN upload -u omnia miniconda/conda-bld/*/*.tar.bz2
```
Note that the [binstar token](http://docs.binstar.org/token_gen.html) stored in `$BINSTAR_TOKEN` must *not* be made public, since a malicious attacker could replace our packages if they got hold of it. Instead, the binstar token must be encrypted.  Currently, we use the [Environment Injector Plugin](https://wiki.jenkins-ci.org/display/JENKINS/EnvInject+Plugin) feature "Inject passwords to the build as environment variables" for this purpose on a per-project basis.

#### ***`linux` builds***
[ [project page] ](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/) [ [configuration] ](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/configure) [ [last build log] ](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/lastBuild/consoleFull) [![Build Status](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/badge/icon)](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/)

`linux` builds are performed using a [`vagrant box`](https://www.vagrantup.com) provisioned from [this set of provisioning scripts](https://github.com/omnia-md/virtual-machines/tree/master/linux) within the Omnia [`virtual-machines`](https://github.com/omnia-md/virtual-machines) repo.  The VM is run on `macmini.choderalab.org`.

The build proceeds roughly as with the `osx` build above, except this build is done within the VM.

Since provisioning the `vagrant box` takes several hours, we avoid reprovisioning a new box every time.  The first commands in the build are
```bash
# Start the VM
cd virtual-machines/linux
vagrant halt
vagrant up
```
If the Jenkins `$WORKSPACE` directory was completely deleted (via "Workspace > Wipe Out Current Workspace"), the vagrant box will be provisioned from scratch and then booted up.  Otherwise, if the vagrant box is found in the existing workspace, it will simply be booted up (which only takes a few seconds). **Note that the `texlive` installation portion of provisioning the vagrant box is prone to failure, and may cause the build to fail if the workspace has recently been deleted.**


#### ***`win` builds***

Windows builds are currently not automated, though there are plans to do this in the near future.  @bas-rustenburg will head up this effort.


### OpenMM tarball builds