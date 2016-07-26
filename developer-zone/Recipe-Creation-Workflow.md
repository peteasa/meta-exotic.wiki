<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / Recipe Creation Workflow</sup>

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Per Yocto Recipe Details|Per-Yocto-Recipe-Details]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[References]]</sup>

''native'' build once<br>
''cross'' build once per target, run on native, output code for target<br>
''crosssdk'' build once per sdk, run on native, output code for sdk<br>
''cross-canadian'' build once per sdk, run on sdk, output code for target<br>

Whilst native.bbclass and nativesdk.bbclass are useful generally, cross.bbclass is only useful for GNU tool projects like binutils/gcc/gdb.

use BBCLASSEXTEND = "native nativesdk" to bake binaries for the build architecture (native) and for target sdk architecture. The target sdk architecture is described in the SDKMACHINE variable and the build architecture is the architecture of the machine executing bitbake. BBCLASSEXTEND = "native nativesdk" will allow you to bake recipes that are "virtual" using the suffix native ( ie ${PN}-native) and the prefix nativesdk (ie nativesdk-${PN})

''look at staging and other do_populate_sysroot issues''

look in scripts for list of input and output directories to see where stuff is sent:
<pre>do_populate_sysroot[sstate-inputdirs] = "${SYSROOT_DESTDIR}/${STAGING_DIR_HOST}/ ${SYSROOT_DESTDIR}/${STAGING_DIR_TARGET}/${target_base_libdir}/"
do_populate_sysroot[sstate-outputdirs] = "${STAGING_DIR_HOST}/ ${STAGING_DIR_TCBOOTSTRAP}/${target_base_libdir}/"
</pre>
Confirm this in the log.do_populate_sysroot output that shows:
<pre>DEBUG: Staging files from /home/pas/Projects/meta-yocto-parallella/parallella-yoctobuild/build_parallella/tmp/work/x86_64-poky-linux-gnueabi/gcc-cross-initial-arm/4.9.1-r0/sysroot-destdir/home/pas/Projects/meta-yocto-parallella/parallella-yoctobuild/build_parallella/tmp/sysroots/x86_64-linux to /home/pas/Projects/meta-yocto-parallella/parallella-yoctobuild/build_parallella/tmp/sysroots/x86_64-linux
DEBUG: Staging files from /home/pas/Projects/meta-yocto-parallella/parallella-yoctobuild/build_parallella/tmp/work/x86_64-poky-linux-gnueabi/gcc-cross-initial-arm/4.9.1-r0/sysroot-destdir/home/pas/Projects/meta-yocto-parallella/parallella-yoctobuild/build_parallella/tmp/sysroots/parallella-hdmi/lib to /home/pas/Projects/meta-yocto-parallella/parallella-yoctobuild/build_parallella/tmp/sysroots/parallella-hdmi-tcbootstrap/lib
</pre>
''look at image packaging issues''

switch on logging in meta/lib/oe/package_manager.py - ``self.smart_opt = " --option=rpm-log-level=debug --log-level=debug --data-dir`` Notice removed ``--quiet`` and replaced with ``--option=rpm-log-level=debug --log-level=debug``

``bitbake -v hdmi-image > ../../LogFiles/hdmi-image-bitbake-v 2>&1``


''look at dependencies''

:``bitbake -g epiphany-elf-newlib -u depexp``
''to see if a given recipe is skipped''

:``bitbake-layers show-recipes | grep oina`` 
''to look at final result of a given variable''

:``bitbake -e oina-image-debug | grep PREFERRED_PROVIDER_virtual/kernel``

Things to look for:

:PREFERRED_PROVIDER_virtual/kernel
:MACHINE_DEVICETREE
:MACHINE_KCONFIG
:PREFERRED_VERSION_linux
Note SRC_URI might be a blank string SRC_URI = "" in the bitbake -e output... but it still could work!

''Always have a go'' (dont just rely on ``bitbake -e`` to debug..) look at the output for example ``.config`` to check that you get what you want:

:``bitbake -c kernel_configme virtual/kernel``

''Create a shell to run a command''

:``bitbake -c devshell epiphany-binutils``
Then look in the log file and run the specific command that failed to help with debug

Gather the logs ``gcc bla bla > CompilerLogFile.txt 2>&1`` and study!

''QA Issue Files / Directories not shipped''

QAIssueInstalledButNotShipped <br>{{QAIssueInstalledButNotShipped}}

''QA Issue file contains bad RPATH''

QAIssueBadRPATHInFile <br>{{QAIssueBadRPATHInFile}}

ERRORInstallFilesIntoSharedArea<br>{{ERRORInstallFilesIntoSharedArea}}

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Per Yocto Recipe Details|Per-Yocto-Recipe-Details]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[References]]</sup>