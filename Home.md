# Yocto Toolchain Installation For Out Of Yocto Builds #
## 1. Prerequisites ##
The generation of the toolchain necessitates a complete Yocto build environment.

## 2. Building a toolchain ##
Setting up the environment:

    $ cd ~/var-fsl-yocto
    $ MACHINE=imx8mp-var-dart DISTRO=fslc-xwayland . var-setup-release.sh build_xwayland
    
Building the toolchain: 

    $  bitbake meta-toolchain

## 3. Building a complete SDK ##
In order to compile applications that necessitate libraries besides glibc, it is essential to build an SDK that encompasses developmental editions of all the libraries within the rootfs image, rather than solely the fundamental toolchain.

    $ cd ~/var-fsl-yocto
    $ MACHINE=imx8mp-var-dart DISTRO=fslc-xwayland . var-setup-release.sh build_xwayland

For instance, when using the fsl-image-gui image:

    $  bitbake -c populate_sdk fsl-image-gui

## 4. Install the toolchain/SDK ##
Execute the generated script located in tmp/deploy/sdk/ to install the tools.
For instance:

    $ tmp/deploy/sdk/fslc-xwayland-glibc-x86_64-fsl-image-gui-armv8a-imx8mp-var-dart-toolchain-4.0.sh

Please be aware that the toolchain/script name is subject to variation based on your build machine and the bitbaked image/recipe. Therefore, it might undergo alterations.

Please proceed by accepting all the default options, and upon completing the installation, you should observe the following outcome:

    SDK has been successfully set up and is ready to be used.

## 5 Use the toolchain/SDK ##
Whenever you intend to use the toolchain in a new shell session, it is necessary to source the environment setup script:

    $ source /opt/fslc-xwayland/4.0/environment-setup-armv8a-fslc-linux
    $ export LDFLAGS=