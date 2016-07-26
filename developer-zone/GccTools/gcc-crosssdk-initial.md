<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc-crossdk-initial</sup>

Uses:

* [[binutils-crosssdk]]

Configured with:
<pre>--host=x86_64-linux --target=x86_64-pokysdk-linux
--with-sysroot=/not/exist
--with-build-sysroot=work/x86_64-linux/gcc-crosssdk-initial-x86_64/5.2.0-r0/gcc-5.2.0/build.x86_64-linux.x86_64-pokysdk-linux/tmpsysroot
--with-libtool-sysroot=sysroots/x86_64-linux
</pre>

Provides / depends on:
<pre>PN = "gcc-crosssdk-initial-${TARGET_ARCH}"
PROVIDES = "virtual/${TARGET_PREFIX}gcc-initial-crosssdk"
DEPENDS = "virtual/${TARGET_PREFIX}binutils-crosssdk gettext-native ${NATIVEDEPS}"
</pre>
cross.bbclass: [[STAGING_DIR_HOST]] = "${STAGING_DIR}/${HOST_ARCH}${HOST_VENDOR}-${HOST_OS}" = sysroots/x86_64-linux
gcc-cross-initial.inc: ${STAGING_DIR_TCBOOTSTRAP}/${target_base_libdir}/" = sysroots/x86_64-pokysdk-linux/lib

populate_sysroot has:

* Staging files from .../sysroot-destdir/.../sysroots/x86_64-linux to .../sysroots/x86_64-linux
* Staging files from .../sysroot-destdir/.../opt/poky/2.0.1/sysroots/x86_64-pokysdk-linux/lib to .../sysroots/x86_64-nativesdk-pokysdk-linux-tcbootstrap/opt/poky/2.0.1/sysroots/x86_64-pokysdk-linux/lib
