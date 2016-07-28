<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / MULTIMACH_TARGET_SYS</sup>

`MULTIMACH_TARGET_SYS` is used to define the [[WORKDIR]] and in [[STAMPCLEAN]] and other system state algorithms to separates files for different machines such that you can build for multiple target machines using the same output directories.  The [[MULTIMACH_HOST_SYS]] variable is used to create a build [[CCACHE_DIR]] for each host machine.

* build.py: stamp = d.getVarFlag(taskflagname, 'stamp-base-clean', True) or d.getVar('STAMPCLEAN', True)
* cache.py: self.stampclean = self.getvar('STAMPCLEAN', metadata)
* sstate.bbclass: stamp_clean = d.getVar("STAMPCLEAN", True)
* sstatesig.py: localdata.setVar('MULTIMACH_TARGET_SYS', '*')

`MULTIMACH_TARGET_SYS` is used in nativesdk.bbclass to define the [[STAGING_DIR_TARGET]]

* nativesdk.bbclass: [[STAGING_DIR_TARGET]] = "${STAGING_DIR}/${[[MULTIMACH_TARGET_SYS]]}"

The default setting for this is found in the bitbake.conf file and modified in other places:

* bitbake.conf: MULTIMACH_TARGET_SYS = "${[[PACKAGE_ARCH]]}${[[TARGET_VENDOR]]}-${[[TARGET_OS]]}"
* cross.bbclass: MULTIMACH_TARGET_SYS = "${PACKAGE_ARCH}${BUILD_VENDOR}-${BUILD_OS}"
* cross-canadian.bbclass: MULTIMACH_TARGET_SYS = "${PACKAGE_ARCH}${HOST_VENDOR}-${HOST_OS}"

