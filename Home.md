Welcome to the MagikCraft wiki!


Here is how everything gets built:

## Base MC images

The [base docker images](https://hub.docker.com/repository/docker/magikcraft/minecraft) are built from the [magikcraft/minecraft](https://github.com/Magikcraft/minecraft) repo via a Docker automated build on git push. 

Different MC server / JVM combos are in different branches in that repo. They have only the MC server, and in the case of the Nukkit server, a recent build of Pokkit from [our fork](https://github.com/Magikcraft/Pokkit) (which tracks [PetteriM1/Pokkit](https://github.com/PetteriM1/Pokkit).

## MagikCraft releases

On a `v.*` tag, a GitHub action runs that creates a Release Zip, and also publishes images to Docker Hub as [magikcraft/magikcraft](https://hub.docker.com/repository/docker/magikcraft/magikcraft). These are based on the magikcraft/minecraft image and have the latest release of MagikCraft in them.

## Testing a ScriptCraft Modular Architecture Plugin using the MagikCraft releases

For an example of using these images in a GitHub Action to test your package, take a look at the workflow in [this fork](https://github.com/Magikcraft/jx/blob/magikcraft-integration/.github/workflows/test.yml) of [@hb432's JX library](https://github.com/hb432/jx).

It uses ideas from [this article](https://medium.com/8fit-tech-blog/github-actions-running-javascript-unit-tests-on-docker-20e2426ddc1), and a GitHub matrix build, to test the package on MagikCraft on several different server / JVM combos.