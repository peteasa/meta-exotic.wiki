<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / TARGET_PREFIX</sup>

`TARGET_PREFIX` is the name given to the compiler and is derived from a set of variables:

* bitbake.conf: TARGET_PREFIX = "${TARGET_SYS}-" = "arm-poky-linux-gnueabi-"
* crosssdk.bbclass: TARGET_PREFIX = "${SDK_PREFIX}" = "x86_64-pokysdk-linux-"
* nativesdk.bbclass: TARGET_PREFIX = "${BUILD_PREFIX}" = 

Ref: gcc-configure-common.inc<br>
The program-prefix is configured as the compiler is configured during the build process:
<pre>--program-prefix=${TARGET_PREFIX}</pre>

* bitbake.conf: TARGET_ARCH = "${TUNE_ARCH}" = "arm"
* overridden by poky.conf: TARGET_VENDOR = "-poky"
* overridden by tclibc-glibc.inc: <pre>``LIBCEXTENSION = "${@['', '-gnu'][(d.getVar('ABIEXTENSION', True) or '') != '']}" = "-gnu"``</pre>
* overridden by arch-arm.inc: ABIEXTENSION = "eabi"
* bitbake.conf: TARGET_OS = "linux${LIBCEXTENSION}${ABIEXTENSION}" = linux-gnueabi
* bitbake.conf: <pre>``TARGET_SYS = "${TARGET_ARCH}${TARGET_VENDOR}${@['-' + d.getVar('TARGET_OS', True), ''][d.getVar('TARGET_OS', True) == ('' or 'custom')]}"``</pre>
* bitbake.conf: TARGET_PREFIX = "${TARGET_SYS}-" = "arm-poky-linux-gnueabi-"

