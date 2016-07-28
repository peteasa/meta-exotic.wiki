<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc-cross-initial</sup>

Uses:

* [[gcc-source]] shared source folder ([[WORKDIR]] = tmp/work-shared/gcc-5.2.0-r0)
* [[binutils-cross]]

Used by:

* [[glibc]]
* [[libgcc-initial]]

Produces staging in two sysroot directories:

* sysroots/x86_64-linux/usr/bin/arm-poky-linux-gnueabi.gcc-cross-initial-arm
* sysroots/x86_64-linux/usr/include/gcc-build-internal-arm-poky-linux-gnueabi
* sysroots/x86_64-linux/usr/include/gcc-build-internal-arm-poky-linux-gnueabi/arm-poky-linux-gnueabi/libgcc
* sysroots/parallella-hdmi-tcbootstrap/lib

Configured with:
<pre>--host=x86_64-linux --target=arm-poky-linux-gnueabi
--with-sysroot=/not/exist
--with-build-sysroot=work/x86_64-linux/gcc-cross-initial-arm/5.2.0-r0/gcc-5.2.0/build.x86_64-linux.arm-poky-linux-gnueabi/tmpsysroot
</pre>

Provides / depends on:<br>
PN = "gcc-cross-initial-${TARGET_ARCH}"<br>
PROVIDES = "virtual/${TARGET_PREFIX}gcc-initial"<br>
DEPENDS = "virtual/${TARGET_PREFIX}binutils ${NATIVEDEPS}"<br>
[[CROSS_TARGET_SYS_DIR]]_append = ".${PN}"<br>

Notice that gcc-cross-initial build products are put into two output sysroot directories:

do_populate_sysroot[sstate-inputdirs] = "${SYSROOT_DESTDIR}/${[[STAGING_DIR_HOST]]}/ ${SYSROOT_DESTDIR}/${[[STAGING_DIR_TARGET]]}/${target_base_libdir}/"<br>
do_populate_sysroot[sstate-outputdirs] = "${[STAGING_DIR_HOST]]}/ ${STAGING_DIR_TCBOOTSTRAP}/${target_base_libdir}/"<br>

cross.bbclass: [[STAGING_DIR_HOST]] = "${STAGING_DIR}/${HOST_ARCH}${HOST_VENDOR}-${HOST_OS}" = sysroots/x86_64-linux<br>
gcc-cross-initial.inc: ${STAGING_DIR_TCBOOTSTRAP}/${target_base_libdir}/" = sysroots/parallella-hdmi-tcbootstrap/lib<br>
STAGING_DIR_TCBOOTSTRAP = "${[[STAGING_DIR_TARGET]]}-tcbootstrap" = sysroots/parallella-hdmi-tcbootstrap<br>

populate_sysroot has:

* Staging files from .../sysroot-destdir/.../sysroots/x86_64-linux to .../sysroots/x86_64-linux
 * ${[[STAGING_DIR_HOST]]} overridden in cross.bbclass: [[STAGING_DIR_HOST]] = "${STAGING_DIR} / ${HOST_ARCH}${HOST_VENDOR}-${HOST_OS}"
* Staging files from .../sysroot-destdir/.../sysroots/parallella-hdmi/lib to .../sysroots/parallella-hdmi-tcbootstrap/lib
 * ${STAGING_DIR_TCBOOTSTRAP} / ${target_base_libdir}/
  * "${[[STAGING_DIR_TARGET]]}-tcbootstrap"
 * from crosssdk.bbclass: [[STAGING_DIR_TARGET]] = "${STAGING_DIR}/${SDK_ARCH}-${SDKPKGSUFFIX}${SDK_VENDOR}-${SDK_OS}"

