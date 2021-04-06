The following prerequisites need to be met: (Ubuntu 18.04)

- git lfs
  - `apt-get install git-lfs`

## Installation
Follow the steps outlined in [the installation documentation](https://github.com/cosmoscout/cosmoscout-vr/blob/feature/vestec/docs/install.md).  
After running `git submodule update --init` create a script with the following content and execute it:

```shell
#!/bin/bash
DIR=$PWD

git submodule update --init

cd "$DIR/externals/zipper"
git submodule update --init

cd "$DIR/externals/oidn"
git lfs install && git submodule update --init
```
