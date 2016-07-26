<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / [[Introduction]] / [[Interesting defaults]] / Architecture Dependent Paths</sup>

There are various significant architecture dependent paths that are configured when the compiler is built (see autotools.bbclass):
<pre>CONFIGUREOPTS = " --build=${BUILD_SYS} \
		  --host=${HOST_SYS} \
		  --target=${TARGET_SYS} \
		  --prefix=${prefix} \
		  --exec_prefix=${exec_prefix} \
		  --bindir=${bindir} \
		  --sbindir=${sbindir} \
		  --libexecdir=${libexecdir} \
		  --datadir=${datadir} \
		  --sysconfdir=${sysconfdir} \
		  --sharedstatedir=${sharedstatedir} \
		  --localstatedir=${localstatedir} \
		  --libdir=${libdir} \
		  --includedir=${includedir} \
		  --oldincludedir=${oldincludedir} \
		  --infodir=${infodir} \
		  --mandir=${mandir} \
		  --disable-silent-rules \
		  ${CONFIGUREOPT_DEPTRACK} \
		  ${@append_libtool_sysroot(d)}"
</pre>
These paths may be altered as necessary by the various layers for example:

* bitbake.conf: export bindir = "${exec_prefix}/bin"
* native.bbclass: bindir .= "${NATIVE_PACKAGE_PATH_SUFFIX}"
* cross.bbclass: bindir = "${exec_prefix}/bin/${[[CROSS_TARGET_SYS_DIR|https://github.com/peteasa/meta-exotic/wiki/Glossary#cross_target_sys_dir]]}"
* cross-canadian.bbclass: bindir = "${exec_prefix}/bin/${TARGET_ARCH}${TARGET_VENDOR}-${TARGET_OS}"
