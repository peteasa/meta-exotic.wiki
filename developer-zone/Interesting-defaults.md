<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Introduction]] / Interesting defaults</sup>

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Introducing EXOTIC defines|Introducing-EXOTIC-defines]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Per Yocto Recipe Details|Per-Yocto-Recipe-Details]]</sup>

* By default the staging location is defined in staging.bbclass and is modified as necessary (see [[STAGING_DIR_HOST]] for details)
* When a component is built the [[WORKDIR|https://github.com/peteasa/meta-exotic/wiki/Glossary#workdir]], where the yocto build logs and build products are stored, is defined as "${BASE_WORKDIR}/${[[MULTIMACH_TARGET_SYS|https://github.com/peteasa/meta-exotic/wiki/Glossary#multimach_target_sys]]}/${PN}/${EXTENDPE}${PV}-${PR}" see [[MULTIMACH_TARGET_SYS]] for details
* By default the compiler file name is configured as [[TARGET_PREFIX|https://github.com/peteasa/meta-exotic/wiki/Glossary#target_prefix]] (see [[TARGET_PREFIX]] for details).
* By default the compiler file is stored in `bindir`, libraries in `libdir`, lib exec files in `libexecdir` includes in `includedir` etc.  These [[Architecture Dependent Paths]] are derived from various variables
* gcc-configure-common.inc contains a patch to gcc/defaults.h that ensures that system headers and system libs paths are updated see [[Gcc System Paths Patch]]

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Introducing EXOTIC defines|Introducing-EXOTIC-defines]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Per Yocto Recipe Details|Per-Yocto-Recipe-Details]]</sup>