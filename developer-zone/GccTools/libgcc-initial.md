<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / libgcc-initial</sup>

Produces target sysroot in:

* sysroots/parallella-hdmi-tcbootstrap
* sysroots/x86_64-nativesdk-pokysdk-linux-tcbootstrap

Configured with:
<pre>--host=arm-poky-linux-gnueabi --target=arm-poky-linux-gnueabi
</pre>

Provides / depends on:
<pre>DEPENDS = "virtual/${TARGET_PREFIX}gcc-initial"
STAGINGCC = "gcc-cross-initial-${TARGET_ARCH}"
STAGINGCC_class-nativesdk = "gcc-crosssdk-initial-${TARGET_ARCH}"
PATH_prepend = "${STAGING_BINDIR_TOOLCHAIN}.${STAGINGCC}:"
LIBGCCBUILDTREENAME = "gcc-build-internal-initial-"
do_populate_sysroot[sstate-outputdirs] = "${STAGING_DIR_TCBOOTSTRAP}/"
STAGING_DIR_TCBOOTSTRAP=${STAGING_DIR_TARGET}-tcbootstrap
STAGING_BINDIR="${STAGING_DIR_HOST}${bindir}"
</pre>
TARGET_PREFIX=arm-poky-linux-gnueabi-
STAGING_DIR_TCBOOTSTRAP=sysroots/parallella-hdmi-tcbootstrap
STAGING_DIR_NATIVE=sysroots/x86_64-linux
STAGING_DIR_HOST = "${STAGING_DIR}/${MACHINE}" = sysroots/parallella-hdmi
STAGING_DIR_TARGET=sysroots/parallella-hdmi
STAGING_BINDIR=sysroots/parallella-hdmi/usr/bin
STAGING_BINDIR_TOOLCHAIN=sysroots/x86_64-linux/usr/bin/arm-poky-linux-gnueabi

nativesdk:

<pre>STAGING_DIR_TARGET=${STAGING_DIR}/${MULTIMACH_TARGET_SYS}
</pre>
MULTIMACH_TARGET_SYS="x86_64-nativesdk-pokysdk-linux"
STAGING_DIR_TCBOOTSTRAP=sysroots/x86_64-nativesdk-pokysdk-linux-tcbootstrap
STAGING_DIR_NATIVE=sysroots/x86_64-linux
STAGING_DIR_HOST=sysroots/x86_64-nativesdk-pokysdk-linux
STAGING_DIR_TARGET=sysroots/x86_64-nativesdk-pokysdk-linux
