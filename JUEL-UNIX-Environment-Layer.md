# Introduction
JUEL is a binary compatibility layer, and a set of libraries, and other components (e.g. the ELF loader, system call dispatcher, and ```liblinux```) that aims to enable support for running UNIX/Linux applications (primarily, the GNU toolchain), on Orion, without modification.

JUEL itself does not aim to provide direct source compatibility with existing applications, although ```liblinux``` provides emulations of various Linux-specific functionality, but a concurrent goal is to implement POSIX support (and, API extensions for other platforms), in a pervasive manner, in other parts of Orion, where it aids portability.

## About the Name?
The name "JUEL" was initially contrived as an acronym of "_Just Use Enough Linux_" (referring to the primary ambition of being able to reuse various versions of the GNU toolchain, under Orion, without having to maintain full virtual machines, or Docker images of various different Linux distributions, and compiler versions).

In the spirit of UNIX reimplementations, such as XNU, and GNU, it could also be considered a recursive acronym for "_JUEL UNIX Environment Layer_", or "_JUEL UNIX Emulation Layer_".

Conveniently, in [hindsight](https://en.wiktionary.org/wiki/juel), it also happens to be an archaic spelling of "jewel" (a precious gem/artefact, or a well-designed object), making JUEL a valuable component of the Orion system.
