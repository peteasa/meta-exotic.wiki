<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / WORKDIR</sup>

WORKDIR is the location where bitbake stores logfiles and other build artifacts for a particular package.  The default setting for WORKDIR is found in the bitbake.conf file:
<pre>WORKDIR = "${[[BASE_WORKDIR]]}/${[[MULTIMACH_TARGET_SYS]]}/${PN}/${[[EXTENDPE]]}${PV}-${PR}"</pre>
