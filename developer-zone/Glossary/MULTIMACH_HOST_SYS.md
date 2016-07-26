<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / MULTIMACH_HOST_SYS</sup>

`MULTIMACH_HOST_SYS` is used in [[CCACHE_DIR]] (see ccache.bbclass) to cache build products and in nativesdk.bbclass to define the [[STAGING_DIR_HOST]].  The [[MULTIMACH_TARGET_SYS]] is used to create the [[WORKDIR]] and associated sstate.

* nativesdk.bbclass: [[STAGING_DIR_TARGET]] = "${STAGING_DIR}/${[[MULTIMACH_TARGET_SYS]]}"
* sanity.bbclass: subprocess.call(d.expand("mv ${STAGING_DIR_NATIVE}${bindir_native}/${MULTIMACH_HOST_SYS} ${STAGING_BINDIR_CROSS}"), shell=True)
* sanity.bbclass: subprocess.call(d.expand("ln -s ${STAGING_BINDIR_CROSS} ${STAGING_DIR_NATIVE}${bindir_native}/${MULTIMACH_HOST_SYS}"), shell=True)
The default setting for `MULTIMACH_HOST_SYS` is found in the bitbake.conf file:

* bitbake.conf: MULTIMACH_HOST_SYS = "${[[PACKAGE_ARCH]]}${[[HOST_VENDOR]]}-${[[HOST_OS]]}"
