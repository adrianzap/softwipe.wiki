# Installation

Clone this repository to download softwipe:
```
git clone https://github.com/adrianzap/softwipe.git
```

#### Dependencies
There's some dependencies, but fear not! For macOS and Debian-based systems, softwipe can automatically install these dependencies for you. Just run softwipe (`sudo ./softwipe.py` - sudo is most likely required for installing the dependencies); if a dependency cannot be found, it will ask you whether it should automatically install it. Note for Mac users: Homebrew must be installed for the automatic installation of dependencies.

The following tools must be installed:
* Clang (<https://clang.llvm.org>, probably available in your package manager)
* cppcheck (<http://cppcheck.sourceforge.net>, probably available in your package manager)
* clang-tidy (part of LLVM tools (<http://llvm.org>); either clang-tidy is available in your package manager as a standalone (e.g. in apt-get it is), or your package manager includes it in LLVM (e.g. in homebrew this is the case))
* Lizard (<https://github.com/terryyin/lizard>, available in pip)
* KWStyle (<https://kitware.github.io/KWStyle/>)

For make-based projects, you also need:
* compiledb (<https://github.com/nickdiego/compiledb-generator>, available in pip)

Also, if the program you want to check uses make oder CMake as build system, make and CMake must be installed respectively.