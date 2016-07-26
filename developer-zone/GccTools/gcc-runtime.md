<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc-runtime</sup>

Uses:

* [[gcc-source]] shared source folder ([[WORKDIR]] = tmp/work-shared/gcc-5.2.0-r0)
* [[gcc-cross]] (virtual/arm-poky-linux-gnueabi-gcc)
* [[libgcc]]

Produces target sysroot in:

* [[STAGING_DIR_HOST]] = "${STAGING_DIR}/${MACHINE}" = sysroots/parallella-hdmi


Configured with:
<pre>--host=arm-poky-linux-gnueabi --target=arm-poky-linux-gnueabi
--with-sysroot=/not/exist
--with-build-sysroot=sysroots/parallella-hdmi
</pre>

Provides / depends on:
<pre>PROVIDES = "virtual/${TARGET_PREFIX}compilerlibs"
DEPENDS = "virtual/${TARGET_PREFIX}gcc virtual/${TARGET_PREFIX}g++ libgcc"
</pre>
