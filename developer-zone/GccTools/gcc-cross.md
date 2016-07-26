<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc-cross</sup>

Uses:

* [[gcc-source]] shared source folder ([[WORKDIR]] = tmp/work-shared/gcc-5.2.0-r0)
* [[binutils-cross]] (virtual/arm-poky-linux-gnueabi-binutils)
* [[glibc]] (virtual/arm-poky-linux-gnueabi-libc-for-gcc)

Produces target sysroot in:

* [[STAGING_DIR_HOST]] = "${STAGING_DIR}/${HOST_ARCH}${HOST_VENDOR}-${HOST_OS}" = sysroots/x86_64-linux (from cross.bbclass)

Program prefix is:

* TARGET_PREFIX = "${TARGET_SYS}-" = arm-poky-linux-gnueabi-

PN = "gcc-cross-${TARGET_ARCH}"<br>
[[WORKDIR]] = "${BASE_WORKDIR}/${MULTIMACH_TARGET_SYS}/${PN}/${EXTENDPE}${PV}-${PR}"<br>
[[SSTATE_SWSPEC]] = "sstate:${BPN}::${PV}:${PR}::${SSTATE_VERSION}:"<br>
[[STAMP]] = "${STAMPS_DIR}/${MULTIMACH_TARGET_SYS}/${PN}/${EXTENDPE}${PV}-${PR}"<br>
[[STAMPCLEAN]] = "${STAMPS_DIR}/${MULTIMACH_TARGET_SYS}/${PN}/*-*"<br>
