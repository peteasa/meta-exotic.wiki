<sup>[[Home|Home]] / Design Guide</sup>

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]]todo  [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]]todo</sup>

THIS PAGE IS WORK IN PROGRESS

###Basic Target Idea

(BasicPokySDKIdea)
Take gcc as an example.  First [[gcc-cross-initial]] is used to create a simple first stage compiler (host=x86_64-linux, target=arm-poky-linux-gnueabi).  In yocto this is installed in:

1. sysroots/x86_64-linux (${[[STAGING_DIR_HOST|https://github.com/peteasa/meta-exotic/wiki/Glossary#staging_dir_host]]}/ )
2. sysroots/parallella-hdmi-tcbootstrap/lib (${STAGING_DIR_TCBOOTSTRAP}/${target_base_libdir}/)
3. ${D}/${includedir}/gcc-build-internal-initial-${TARGET_SYS}
This compiler is then used by [[glibc]] (host=arm-poky-linux-gnueabi, target=arm-poky-linux-gnueabi) to produce libraries to enable the next stage build.  In yocto these are installed in:

* sysroots/parallella-hdmi (${[[STAGING_DIR_HOST|https://github.com/peteasa/meta-exotic/wiki/Glossary#staging_dir_host]]}${libexecdir})
Now the [[gcc-cross]] compiler is built (host=x86_64-linux, target=arm-poky-linux-gnueabi) that is capable of building the final compiler.  In yocto this is installed in:

* sysroots/x86_64-linux (${[[STAGING_DIR]]}/${[[HOST_ARCH]]}${[[HOST_VENDOR]]}-${[[HOST_OS]]})
Now [[gcc]] compiler is built for the target (host=arm-poky-linux-gnueabi, target=arm-poky-linux-gnueabi).  In yocto this is installed in:

* sysroots/parallella-hdmi (${[[STAGING_DIR_HOST|https://github.com/peteasa/meta-exotic/wiki/Glossary#staging_dir_host]]})

For an exotic processor / microcontroller we modify this basic flow by adding a new target (EXOTIC_TARGET_?) so the final [[epiphany-elf-gcc]] build uses for example EXOTIC_TARGET_SYS for the target configuration.  To facilitate this in yocto we keep a copy of the original TARGET_? variables in a set of new variables TARGET_?_GVARIABLE and then assign EXOTIC_TARGET_? so that the epiphany-elf compiler is built (host=arm-poky-linux-gnueabi, target=epiphany-elf).  Similar changes are made to the earlier compiler stages.

###Interesting defaults

* By default the staging location is defined in staging.bbclass and is modified as necessary (see [[STAGING_DIR_HOST|https://github.com/peteasa/meta-exotic/wiki/Glossary#staging_dir_host]] for details)
* When a component is built the [[WORKDIR]], where the yocto build logs and build products are stored, is defined as "${BASE_WORKDIR}/${[[MULTIMACH_TARGET_SYS]]}/${PN}/${EXTENDPE}${PV}-${PR}" see [[MULTIMACH_TARGET_SYS]] for details
* By default the compiler file name is configured as [[TARGET_PREFIX]]
* By default the compiler file is stored in ''bindir'', libraries in ''libdir'', lib exec files in ''libexecdir'' includes in ''includedir'' etc.  These ArchitectureDependentPaths are derived from various variables
* gcc-configure-common.inc contains a patch to gcc/defaults.h that ensures that system headers and system libs paths are updated see GccSystemPathsPatch

Ref: Look also at https://wiki.gentoo.org/wiki/Embedded_Handbook/General/Creating_a_cross-compiler#GCC_Stage_1_.28C_only.29 http://crosstool-ng.org/#status http://preshing.com/20141119/how-to-build-a-gcc-cross-compiler/

###work in progress
Overview of the work flow:  RecipeCreationWorkflow
PerYoctoRecipeDetails

##Overview of the compiler build

#build binutils
#build kernel headers
#build libc headers
#build gcc stage1 (c-only)
#build libc
#build gcc stage2 (c/c++ and other languages)
Various files are produced that form the compiler (see [[gcc]], [[glibc]]). General linking order:  crt1.o crti.o crtbegin.o [-L paths] [user objects] [gcc libs] [C libs] [gcc libs] crtend.o crtn.o


<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]]todo  [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]]todo</sup>