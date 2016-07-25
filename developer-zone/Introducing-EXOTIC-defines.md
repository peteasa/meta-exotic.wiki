<sup>[[Home|Home]] / [[Design Guide|Design-guide]] / [[Introduction]] / Introducing EXOTIC defines</sup>

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Basic Poky SDK Idea|Basic-Poky-SDK-Idea]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Interesting defaults|Interesting-defaults]]</sup>

The best way to understand the ?_GVARIABLE and EXOTIC_? variables is by example.  Take the example of epiphany-elf-gcc-cross-canadian (built with --host=x86_64-pokysdk-linux --target=epiphany-elf).

The Yocto python code parses the various file in a particular sequence and at several points this process the TARGET_SYS variable is set.
1. First in bitbake.conf:
```
TARGET_SYS = "${TARGET_ARCH}${TARGET_VENDOR}${@['-' + d.getVar('TARGET_OS', True), ''][d.getVar('TARGET_OS', True) == ('' or 'custom')]}"
```
2. And in meta-exotic/conf/site.conf:
```
EXOTIC_TARGET_SYS = ""
```
3. Then in epiphany-elf-gcc-cross-canadian_4.8.bb:
```
EXOTIC_TARGET_SYS = "epiphany-elf"
```
4. Then in meta-exotic/classes/autotools_exotic.bbclass:
```
TARGET_SYS_GVARIABLE := "${TARGET_SYS}"
TARGET_SYS = "${EXOTIC_TARGET_SYS}"
```
Looking in the bitbake -e output for this build we see:
```
#   set in poky/meta/conf/bitbake.conf:123
#     "${TARGET_ARCH}${TARGET_VENDOR}${@['-' + d.getVar('TARGET_OS', True), ''][d.getVar('TARGET_OS', True) == ('' or 'custom')]}"
#   set in meta-exotic/classes/autotools_exotic.bbclass:46
#     "${EXOTIC_TARGET_SYS}"
#   override[GVARIABLE]:set meta-exotic/conf/site.conf:28
#     ""
#   override[GVARIABLE]:immediate meta-exotic/classes/autotools_exotic.bbclass:34
#     "${TARGET_SYS}"
# pre-expansion value:
#   "${EXOTIC_TARGET_SYS}"
TARGET_SYS="epiphany-elf"
```
Step 2. ensures that if there are no bb files that use the EXOTIC_TARGET_SYS variable that a suitable default value is used.  Step 3 overwrites this with "epiphany-elf" and as no further changes are made this is what EXOTIC_TARGET_SYS will have when bitbake takes any action with this variable.

Step 4 is more complex and contains the key to how the whole thing works.  First TARGET_SYS_GVARIABLE is immediately assigned (:=) to whatever TARGET_SYS has at the time that the python code parses the file.  In this example:
```
# $TARGET_SYS_GVARIABLE [2 operations]
#   set in meta-exotic/conf/site.conf:28
#     ""
#   immediate meta-exotic/classes/autotools_exotic.bbclass:34
#     "${TARGET_SYS}"
# pre-expansion value:
#   "arm-poky-linux-gnueabi"
TARGET_SYS_GVARIABLE="arm-poky-linux-gnueabi"
```
So the ?_GVARIABLES are used to take an immediate snapshot of the value of the variables effectively at the start of the bb file processing.  The second part of Step 4 replaces TARGET_SYS with the value that is needed to ensure that the epiphany-elf-gcc-cross-canadian build is correctly configured with --target=epiphany-elf.

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Basic Poky SDK Idea|Basic-Poky-SDK-Idea]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Interesting defaults|Interesting-defaults]]</sup>