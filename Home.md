# Host Setup #
## 1. Prerequisites ##
The generation of the toolchain necessitates a complete Yocto build environment.

## 2. Building a toolchain ##
The generation of the toolchain necessitates a complete Yocto build environment. 
    
    $ sudo apt-get update
    
Then, install the following packages: 

    $ sudo apt-get install gawk wget git diffstat unzip texinfo gcc-multilib \
    build-essential chrpath socat cpio python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping libsdl1.2-dev xterm libyaml-dev libssl-dev \
    autoconf libtool libglib2.0-dev libarchive-dev sed cvs subversion coreutils \
    texi2html docbook-utils help2man make gcc g++ desktop-file-utils libgl1-mesa-dev \
    libglu1-mesa-dev mercurial automake groff curl lzop asciidoc u-boot-tools dos2unix \
    mtd-utils pv libncurses5 libncurses5-dev libncursesw5-dev libelf-dev zlib1g-dev bc \
    rename zstd libgnutls28-dev python3-git python python-pysqlite2 zstd liblz4-tool