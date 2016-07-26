<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / CROSS_TARGET_SYS_DIR</sup>

`CROSS_TARGET_SYS_DIR` is not a global variable, it is only used in cross compilation.  `CROSS_TARGET_SYS_DIR` defines where in the file system the cross compiler build products are located (see ArchitectureDependentPaths).  The default for this is defined in cross.bbclass and updated in other layers:

* cross.bbclass: CROSS_TARGET_SYS_DIR = "${TARGET_SYS}"
* gcc-cross-initial.inc: CROSS_TARGET_SYS_DIR_append = ".${PN}"

