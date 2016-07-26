<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / STAMP</sup>

`STAMP` is used in the system state algorithms.  The default setting for this is found in the bitbake.conf file:

* STAMP = "${STAMPS_DIR}/${[[MULTIMACH_TARGET_SYS]]}/${PN}/${EXTENDPE}${PV}-${PR}"