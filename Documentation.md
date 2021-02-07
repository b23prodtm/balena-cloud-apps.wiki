# Commands manual
Package URL: [NodeJS `betothreeprod/balena-cloud`](https://www.npmjs.com/package/balena-cloud)

* *post_install*

  Initialize and restore links with balena-cloud current installation.
  Scan sub-folder for any *Dockerfile* to add to the template dependencies.
  Template environment files common.env and `$(arch).env`

* *init_functions*

  Its a wrapper to LSB /lib/lsb/init-functions (Unix-like)
  It also provides minimal logging functions to all platforms

* *docker_build (private build)*

  Base balenalib/raspberrypi3 images may be built from a Mac or PC without any specific cross-build backend software
  It pulls, builds new layers and stacks in [Docker Hub](hub.docker.com)
  This methods manages tagging functionality of `docker` CLI

* *balena_deploy (public build)*

  Publish the package as a built image to different targets (local balenaOS machine, remote balenaOS machine, [Docker Hub](hub.docker.com))
  It can run a no-argument function which will prompt into the CLI

* *auto_reboot*
  Check if the debian package manager (dpkg) needs a restart and send the corresponding signal.
  
