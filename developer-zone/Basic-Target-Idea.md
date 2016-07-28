<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Introduction]] / Basic Target Idea</sup>

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Why use meta-exotic|Why-use-meta-exotic]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Basic Poky SDK Idea|Basic-Poky-SDK-Idea]]</sup>

####gcc build in Yocto

Yocto follows the basic flow to create [[gcc]], so for [[gcc]] as an example.  First [[gcc-cross-initial]] is used to create a simple first stage compiler (host=x86_64-linux, target=arm-poky-linux-gnueabi).  In yocto the install processes installs the build products into the [[WORKDIR]]/image folder

* ${[[D]]}/${includedir}/gcc-build-internal-initial-${TARGET_SYS}

and then to two staging sysroot directories:

1. sysroots/x86_64-linux (${[[STAGING_DIR_HOST|https://github.com/peteasa/meta-exotic/wiki/Glossary#staging_dir_host]]}/ )
2. sysroots/parallella-hdmi-tcbootstrap/lib (${STAGING_DIR_TCBOOTSTRAP}/${target_base_libdir}/)

This compiler is then used by [[glibc]] (host=arm-poky-linux-gnueabi, target=arm-poky-linux-gnueabi) to produce libraries to enable the next stage build.  In yocto these are installed in:

* sysroots/parallella-hdmi (${[[STAGING_DIR_HOST|https://github.com/peteasa/meta-exotic/wiki/Glossary#staging_dir_host]]}${libexecdir})

Now the [[gcc-cross]] compiler is built (host=x86_64-linux, target=arm-poky-linux-gnueabi) that is capable of building the final compiler.  In yocto this is installed in:

* sysroots/x86_64-linux (${STAGING_DIR}/${HOST_ARCH}${HOST_VENDOR}-${HOST_OS})

Now the [[gcc]] compiler is built for the target (host=arm-poky-linux-gnueabi, target=arm-poky-linux-gnueabi).  In yocto this is installed in:

* sysroots/parallella-hdmi (${[[STAGING_DIR_HOST|https://github.com/peteasa/meta-exotic/wiki/Glossary#staging_dir_host]]})

####exotic gcc build in Yocto

For an exotic processor / microcontroller we modify this basic flow by adding a new target (EXOTIC_TARGET_?) so the final [[epiphany-elf-gcc]] build uses for example `EXOTIC_TARGET_SYS` for the target configuration.  To facilitate this in yocto we keep a copy of the original `TARGET_?` variables in a set of new variables `TARGET_?_GVARIABLE` and then assign `EXOTIC_TARGET_?` so that the epiphany-elf compiler can be built (host=arm-poky-linux-gnueabi, target=epiphany-elf).  Similar changes are made to all the compiler stages.  The details of the new variables is found in a later section (see [[Introducing EXOTIC defines|Introducing-EXOTIC-defines]]).

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Why use meta-exotic|Why-use-meta-exotic]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Basic Poky SDK Idea|Basic-Poky-SDK-Idea]]</sup>
