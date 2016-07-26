<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / STAMPCLEAN</sup>

`STAMPCLEAN` is used in the system state algorithms, the default setting for this is found in the bitbake.conf file:

* bitbake.conf: STAMPCLEAN = "${STAMPS_DIR}/${[[MULTIMACH_TARGET_SYS]]}/${PN}/*-*"
* gcc-source.inc: STAMPCLEAN = "${STAMPS_DIR}/work-shared/gcc-${PV}-*"
* build.py: stamp = d.getVarFlag(taskflagname, 'stamp-base-clean', True) or d.getVar('STAMPCLEAN', True)
* cache.py: self.stampclean = self.getvar('STAMPCLEAN', metadata)
* sstate.bbclass: stamp_clean = d.getVar("STAMPCLEAN", True)