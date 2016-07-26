<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc-cross-canadian</sup>

Uses:

* [[gcc-cross]]
* [[binutils-crosssdk]]
* [[glibc]]

Produces target sysroot in:

* /opt/poky/2.0.1/sysroots/x86_64-pokysdk-linux

Configured with:
<pre>--host=x86_64-pokysdk-linux --target=arm-poky-linux-gnueabi
--with-sysroot=/not/exist
--with-build-sysroot=sysroots/parallella-hdmi
</pre>

Provides / depends on:
<pre>PN = "gcc-cross-canadian-${TRANSLATED_TARGET_ARCH}"
DEPENDS = "virtual/${TARGET_PREFIX}gcc virtual/${HOST_PREFIX}binutils-crosssdk virtual/nativesdk-${HOST_PREFIX}libc-for-gcc nativesdk-gettext"
</pre>
