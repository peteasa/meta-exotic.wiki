<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc-cross</sup>

Uses:

* [[gcc-source]] shared source folder ([[WORKDIR]] = tmp/work-shared/gcc-5.2.0-r0)
* [[binutils-cross]] (virtual/arm-poky-linux-gnueabi-binutils)
* [[glibc]] (virtual/arm-poky-linux-gnueabi-libc-for-gcc)

Used by:

* [[binutils]]
* [[binutils-cross-canadian]]
* [[gcc]]
* [[gcc-cross-canadian]]
* [[gcc-runtime]]

Produces target sysroot in:

* [[STAGING_DIR_HOST]] = "${STAGING_DIR}/${HOST_ARCH}${HOST_VENDOR}-${HOST_OS}" = sysroots/x86_64-linux (from cross.bbclass)

Program prefix is:

* TARGET_PREFIX = "${TARGET_SYS}-" = arm-poky-linux-gnueabi-

PN = "gcc-cross-${TARGET_ARCH}"<br>
[[WORKDIR]] = "${BASE_WORKDIR}/${MULTIMACH_TARGET_SYS}/${PN}/${EXTENDPE}${PV}-${PR}"<br>
[[SSTATE_SWSPEC]] = "sstate:${BPN}::${PV}:${PR}::${SSTATE_VERSION}:"<br>
[[STAMP]] = "${STAMPS_DIR}/${MULTIMACH_TARGET_SYS}/${PN}/${EXTENDPE}${PV}-${PR}"<br>
[[STAMPCLEAN]] = "${STAMPS_DIR}/${MULTIMACH_TARGET_SYS}/${PN}/*-*"<br>

Configured with:
<pre>--host=x86_64-linux --target=arm-poky-linux-gnueabi
--with-sysroot=/not/exist
--with-build-sysroot=sysroots/parallella-hdmi
</pre>

Provides / depends on:
<pre>PN = "gcc-cross-${TARGET_ARCH}"
DEPENDS = "virtual/${TARGET_PREFIX}binutils virtual/${TARGET_PREFIX}libc-for-gcc ${EXTRADEPENDS} ${NATIVEDEPS}"
PROVIDES = "virtual/${TARGET_PREFIX}gcc virtual/${TARGET_PREFIX}g++"
</pre>

cross.bbclass: STAGING_DIR_HOST = "${STAGING_DIR}/${HOST_ARCH}${HOST_VENDOR}-${HOST_OS}" = sysroots/x86_64-linux

populate_sysroot has:

* Staging files from .../sysroot-destdir/.../sysroots/x86_64-linux to .../sysroots/x86_64-linux

  * cross.bbclass overrides: libexecdir="${exec_prefix}/libexec/${CROSS_TARGET_SYS_DIR}"

   * cross.bbclass overrides: exec_prefix="${STAGING_DIR_NATIVE}${prefix_native}"
