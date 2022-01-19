This repository includes two devcontainer defintions, for app and backend.
Devcontainers are a feature of VsCode and cannot be used in any other IDE at the time (although there should be a way to replicate this in JetBrains IDEs).

The overall concept behind this feature is best explained in this diagram:
![architecture-containers](https://user-images.githubusercontent.com/14072571/139857529-cad12913-b37d-43e9-8f7e-5c9bf3defc9d.png)

Using this feature is highly recommended, but not mandatory.

To be able to run a devcontainer, install the [required extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) and load the folder cotaining the `.devcontainer` folder with VSCode.
VSCode will then ask you to build the container and reopen the folder via the container. On Windows, you might also get asked if you want to clone the repository inside the WSL filesystem for better file I/O performance. This is optional but can help a lot with slow builds.
The initial container build will take some time, as it installs all needed packages and runs a clean `yarn install` without any cache.
After the build is done, you are free to develop as always. Ports should automatically get forwarded to the host os, so youre free to run any development servers inside the container and access them from your host OS.

**Important:** When changing the development environment (node version, package manager, extensions, editor config etc.) for all developers, always make sure to reflect those changes in the devcontainers as well, even if youre not using them.