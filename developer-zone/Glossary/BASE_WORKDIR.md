<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / BASE_WORKDIR</sup>

BASE_WORKDIR is the root folder for all work directories that isused by bitbake to store the build artifacts.  The default setting for this is found in the bitbake.conf file:
<pre>BASE_WORKDIR ?= "${TMPDIR}/work"</pre>
