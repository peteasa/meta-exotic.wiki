<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / libgcc-initial</sup>

Produces staging in two sysroot directories:

* sysroots/parallella-hdmi-tcbootstrap
* sysroots/x86_64-nativesdk-pokysdk-linux-tcbootstrap

Configured with:
<pre>--host=arm-poky-linux-gnueabi --target=arm-poky-linux-gnueabi
</pre>

Provides / depends on:<br>
DEPENDS = "virtual/${TARGET_PREFIX}gcc-initial"<br>
STAGINGCC = "gcc-cross-initial-${TARGET_ARCH}"<br>
STAGINGCC_class-nativesdk = "gcc-crosssdk-initial-${TARGET_ARCH}"<br>
PATH_prepend = "${[[STAGING_BINDIR_TOOLCHAIN]]}.${STAGINGCC}:"<br>
LIBGCCBUILDTREENAME = "gcc-build-internal-initial-"<br>
do_populate_sysroot[sstate-outputdirs] = "${STAGING_DIR_TCBOOTSTRAP}/"<br>
STAGING_DIR_TCBOOTSTRAP=${[[STAGING_DIR_TARGET]]}-tcbootstrap<br>
STAGING_BINDIR="${[[STAGING_DIR_HOST]]}${bindir}"<br>

TARGET_PREFIX=arm-poky-linux-gnueabi-<br>
STAGING_DIR_TCBOOTSTRAP=sysroots/parallella-hdmi-tcbootstrap<br>
STAGING_DIR_NATIVE=sysroots/x86_64-linux<br>
[[STAGING_DIR_HOST]] = "${STAGING_DIR}/${MACHINE}" = sysroots/parallella-hdmi<br>
[[STAGING_DIR_TARGET]]=sysroots/parallella-hdmi<br>
STAGING_BINDIR=sysroots/parallella-hdmi/usr/bin<br>
[[STAGING_BINDIR_TOOLCHAIN]]=sysroots/x86_64-linux/usr/bin/arm-poky-linux-gnueabi<br>

nativesdk:

[[STAGING_DIR_TARGET]]=${STAGING_DIR}/${MULTIMACH_TARGET_SYS}<br>

[[MULTIMACH_TARGET_SYS]]="x86_64-nativesdk-pokysdk-linux"<br>
STAGING_DIR_TCBOOTSTRAP=sysroots/x86_64-nativesdk-pokysdk-linux-tcbootstrap<br>
STAGING_DIR_NATIVE=sysroots/x86_64-linux<br>
[[STAGING_DIR_HOST]]=sysroots/x86_64-nativesdk-pokysdk-linux<br>
[[STAGING_DIR_TARGET]]=sysroots/x86_64-nativesdk-pokysdk-linux<br>
