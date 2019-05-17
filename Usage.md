# Usage

#### Basic usage
Softwipe can be run as follows:
```
softwipe.py [-c | -C] [-M | -m | -l target [target ...]] [-e EXECUTEFILE] programdir
```
Where:

`-c` tells softwipe that your program is C, and `-C` tells softwipe that you program is C++.

`-M` tells softwipe to build your program using CMake, `-m` using make, and `-l` using clang. The `-l` option takes as arguments the files to compile.

`-e` specifies the path to an "execute file" which contains a command line that actually executes your program. This is required, to conduct the memory checks (e.g., leaks, invalid accesses, etc.) using clang sanitizers. 

`programdir` specifies the root directory of your target program.

Here is an example command line for a CMake-based C++ program:
```
softwipe.py -CM path/to/program -e path/to/executefile
```

For more options and further information, run `softwipe.py --help`.