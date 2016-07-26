<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Per Yocto Recipe Details]] / gcc-source</sup>

Creates shared source folder ([[WORKDIR]] = tmp/work-shared/gcc-5.2.0-r0)

PN = "gcc-source-${PV}"<br>
[[WORKDIR]] = "${TMPDIR}/work-shared/gcc-${PV}-${PR}"<br>
[[SSTATE_SWSPEC]] = "sstate:gcc::${PV}:${PR}::${SSTATE_VERSION}:"<br>
[[STAMP]] = "${STAMPS_DIR}/work-shared/gcc-${PV}-${PR}"<br>
[[STAMPCLEAN]] = "${STAMPS_DIR}/work-shared/gcc-${PV}-*"<br>
