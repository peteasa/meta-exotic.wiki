<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / [[Design Guide|Design-guide]] / Introduction</sup>

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Design Guide|Design-guide]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Why use meta-exotic|Why-use-meta-exotic]]</sup>

**Contents**

1. [[Why use meta-exotic|Why-use-meta-exotic]]
2. [[Basic Target Idea|Basic-Target-Idea]]
3. [[Basic Poky SDK Idea|Basic-Poky-SDK-Idea]]
4. [[Introducing EXOTIC defines|Introducing-EXOTIC-defines]]
5. [[Interesting defaults|Interesting-defaults]]

###Introduction

The meta-exotic layer is designed to make it easy (in theory) to build a cross compiler for a new companion processor.  If you already know about yocto and how yocto creates cross compilers you can skip to the most important page that describes [[how meta-exotic overrides key variable to build gcc for a foreign CPU or microcontroller|Introducing-EXOTIC-defines]].  If you are already confused and want to get an overview of yocto first then [read this quick start guide](http://www.yoctoproject.org/docs/latest/yocto-project-qs/yocto-project-qs.html).  If not then read on!

When gcc is built the following steps are taken

1. build binutils
2. build kernel headers
3. build libc headers
4. build gcc stage1 (c-only)
5. build libc
6. build gcc stage2 (c/c++ and other languages)

The result of this process is that various files are produced that form the compiler (see [[gcc]], [[glibc]]). When a source file is built with the compiler gcc creates an object file and then the various libraries are linked with the object file using binutils to produce an executable image or library.  In general terms the linking order is:  crt1.o crti.o crtbegin.o [-L paths] [user objects] [gcc libs] [C libs] [gcc libs] crtend.o crtn.o

This basic flow is followed by the Yocto build system and extended by the meta-exotic layer to allow multiple Microcontroller compilers to be built and installed on the target system.

Click on the link below to continue to the next page:

<sup>[[https://github.com/peteasa/parallella/wiki/images/nuvola/1leftarrow.png]][[Design Guide|Design-guide]] [[https://github.com/peteasa/parallella/wiki/images/nuvola/1rightarrow.png]][[Why use meta-exotic|Why-use-meta-exotic]]</sup>
