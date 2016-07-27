<sup>[[Home|https://github.com/peteasa/parallella/wiki/Home]] / [[parallella-yoctobuild|https://github.com/peteasa/parallella-yoctobuild/wiki/Home]] / [[meta-exotic|Home]] / About</sup>

# Aims of the project

This meta layer was started because it was difficult create the cross compiler for the Epiphany process needed to build the [Epiphany SDK](http://www.adapteva.com/epiphany-sdk/).

The meta layer is a proof of concept for a generic method of creating the set of tools needed to support a Microcontroller or other secondary processor in the [Yocto](http://www.yoctoproject.org/docs/latest/yocto-project-qs/yocto-project-qs.html) environment.

# Epiphany support

The meta-exotic layer is used by https://github.com/peteasa/meta-epiphany/tree/elink-redesign to build the necessary [binutils](https://github.com/adapteva/epiphany-binutils-gdb), [gcc](https://github.com/adapteva/epiphany-gcc) and [newlib](https://github.com/adapteva/epiphany-newlib) libraries needed to cross compile the [Epiphany Library](https://github.com/adapteva/epiphany-libs).  The [Epiphany SDK](http://www.adapteva.com/epiphany-sdk/) is then constructed from these libraries and the epiphany-elf-gcc, epiphany-elf-binutils and epiphany-elf-newlib built with this layer.

The resulting Epiphany SDK has been proven on a [Parallella board](https://www.parallella.org/) thus proving the meta-exotic layer for at least the Epiphany processor.

# Future Microcontroller support

TODO: implement a meta-avr layer (equivalent to meta-epiphany) that will generate an avr-gcc compiler and prove this using the parallella board and an [avr](http://www.atmel.com/products/microcontrollers/avr/) processor





