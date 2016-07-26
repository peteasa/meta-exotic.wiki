<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc</sup>

Uses:

* [[gcc-source]] shared source folder ([[WORKDIR]] = tmp/work-shared/gcc-5.2.0-r0)
* [[gcc-cross]] (virtual/arm-poky-linux-gnueabi-gcc)
* [[gcc-runtime]] (virtual/arm-poky-linux-gnueabi-compilerlibs)

Produces target sysroot in:

* [[STAGING_DIR_HOST]] = "${STAGING_DIR}/${MACHINE}" = sysroots/parallella-hdmi (default)

Program prefix is:

* TARGET_PREFIX = "${TARGET_SYS}-" = arm-poky-linux-gnueabi-

PN = "gcc-${PV}"
[[WORKDIR]] = "${BASE_WORKDIR}/${MULTIMACH_TARGET_SYS}/${PN}/${EXTENDPE}${PV}-${PR}"<br>
[[SSTATE_SWSPEC]] = "sstate:${BPN}::${PV}:${PR}::${SSTATE_VERSION}:"<br>
[[STAMP]] = "${STAMPS_DIR}/${MULTIMACH_TARGET_SYS}/${PN}/${EXTENDPE}${PV}-${PR}"<br>
[[STAMPCLEAN]] = "${STAMPS_DIR}/${MULTIMACH_TARGET_SYS}/${PN}/*-*"<br>
