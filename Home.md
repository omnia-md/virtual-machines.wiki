# Omnia build automation

## Jenkins server

Omnia currently uses the [Jenkins](http://jenkins-ci.org) CI framework to automate building and testing of [`conda` packages](http://www.continuum.io/blog/conda) and tarball distributions of Omnia components.

The master Jenkins installation is http://jenkins.choderalab.org, and is hosted in a special network DMZ at the [Memorial Sloan Kettering Cancer Center](http://mskcc.org) and administered by the Open Systems Group and the [Chodera lab](http://choderalab.org).

### conda package builds of the omnia suite
* ***`osx` builds [![Build Status](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/badge/icon)](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/): [[project page]](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/) [[last build log]](https://jenkins.choderalab.org/job/conda-omnia-release-osx-2/lastBuild/consoleFull)
* ***`linux` builds [![Build Status](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/badge/icon)](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/): [[project page]](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/) [[last build log]](https://jenkins.choderalab.org/job/conda-omnia-release-linux-vagrant/lastBuild/consoleFull)

### OpenMM tarball builds