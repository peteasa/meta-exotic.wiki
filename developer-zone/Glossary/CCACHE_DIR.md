 <sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Glossary]] / CCACHE_DIR</sup>


`CCACHE_DIR` is not a global variable, it is used by bitbake to track the build state of packages.  The default setting for `CCACHE_DIR` is found in the ccache.bbclass file:
<pre>export CCACHE_DIR ?= "${[[TMPDIR]]}/ccache/${[[MULTIMACH_HOST_SYS]]}/${PN}"</pre>
