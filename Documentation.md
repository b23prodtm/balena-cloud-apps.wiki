| Commands manual | Package URL: [NodeJS `betothreeprod/balena-cloud`](https://www.npmjs.com/package/balena-cloud) |
| --- | ---
| **post_install** | *project initialization*
||  Initialize and restore links with balena-cloud current installation.
||  Scan sub-folder for any *Dockerfile* to add to the template dependencies.
||  Template files `dockerfile.template` and `docker-compose.yml` include [balena environment](https://www.balena.io/docs/learn/develop/dockerfile/#dockerfile-templates)  `%variable%` set in `common.env` and `$(arch).env`
| **init_functions** | *daemon messaging and file logging*
||  Its a wrapper to LSB /lib/lsb/init-functions (Unix-like)
||  It also provides minimal logging functions to all platforms
| **docker_build** | *helper script to docker build*
|| Base balenalib/raspberrypi3 images may be built from a Mac or PC without any specific cross-build backend software
||  It pulls, builds new layers and stacks in [Docker Hub](hub.docker.com)
|| This methods manages tagging functionality of `docker` CLI
| **balena_deploy** | *helper script to `docker_build` and `balena`*
||  Publish the package as a built image to different targets (local balenaOS machine, remote balenaOS machine, [Docker Hub](hub.docker.com))
|| It can run a no-argument function which will prompt into the CLI
| **auto_reboot** | *a small thread to keep up-to-date packages*
||  Check if the debian package manager (dpkg) needs a restart and send the corresponding signal.
  
