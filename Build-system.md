## Why not GNU Make?

The build system was revamped in 2022. Here's what was wrong with the old setup:

1. Hand-written Make files are hard to understand which is the opposite of what we want to achieve in HYPED.
2. Making changes was difficult because the dependencies were unclear and the non-standard structure stopped members to get help online.
3. Most projects and companies use CMake which is why not having it prevents members from getting accustomed to it.

That being said, I encourage anyone who decides to make something in C or C++ to set up some Make files by hand. It's a valuable experience, but it limits productivity in way that is not justifiable for the HYPED code base.

## Why CMake?

As of today, CMake is the king in the industry and it's hard to see it go away. That in itself would be enough of a reason to adopt it. However, there are a few more:

1. Easy to reason about: Instead of specifying every step that has to be executed to build a project, CMake allows you to say what the outcome is supposed to be.
2. The libraries we use, like rapidjson, Eigen and GoogleTest all support CMake and are thus very easy to integrate into our project.
3. CMake manages compilers and compile flags by design.
4. It achieves everything that GNU Make does.

## How does CMake work?

As opposed to GNU Make, CMake is strictly speaking not a build system. Rather, it generates build files, in our case Makefiles, that build the project in the way we specified. This is reflected in the way you use it:

The old approach to compiling the `hyped` binary was to run

```
$ make
```

in the top level of the directory.

Now, we have to configure CMake first by running

```
$ mkdir build
$ cd build
$ cmake ..
```

or if you prefer a single command

```
$ cmake -S . -B build
```

Then you can run your `make` commands inside the `build/` directory as usual. The final binary will be created at `run/hyped`.

### Targets

CMake allows you to specify three types of build targets:

1. libraries: binaries that don't run by themselves but are linked against, i.e. used by other targets. For example, we compile each subdirectory of `src/` into a separate library that are then included by the final executable.
2. executables: binaries that can be run. We have two of those, namely `hyped` (the main program) and `testrunner` (the binary that contains all the tests).
3. custom targets: instead of specifying a C++ binary, we tell CMake what it has to do to build the target. This can be whatever we want, really. We use this to format all the source code before compilation and to run the test runner after compilation.

### Setting up the compiler

As of right now, the system only supports 64-bit linux builds. This is obviously a problem as the software is designed to be run on the BBB which is has an ARM CPU. This will be fixed in the beginning of the semester.

Here is how we set the compile flags at the moment:

```cmake

set(CMAKE_CXX_COMPILER "clang++")
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(COVERAGE "Makes the binary produce coverage information")
if(COVERAGE)
  message("coverage:  ON")
  set(COVERAGE_FLAGS "-fprofile-instr-generate -fcoverage-mapping")
else()
  message("coverage:  OFF")
  set(COVERAGE_FLAGS "")
endif()

option(RELEASE "Configures the binary for release")
if (RELEASE)
  message("release:   ON")
  set(OPTIMISATION_FLAGS "-O2")
else()
  message("release:   OFF")
  set(OPTIMISATION_FLAGS "-Og")
endif()

option(PEDANTIC "Enable pedantic warnings" ON)
if(PEDANTIC)
  message("pedantic:  ON")
  set(WARN_FLAGS "-Wall -Wextra -Wpedantic")
else()
  message("pedantic:  OFF")
  set(WARN_FLAGS "")
endif()

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -pthread ${COVERAGE_FLAGS} ${OPTIMISATION_FLAGS} ${WARN_FLAGS}")
set(CMAKE_CXX_LINKER_FLAGS "${CMAKE_CXX_LINKER_FLAGS} -stdlib=libc++ -lpthread ${WARN_FLAGS}")

message("compile flags: ${CMAKE_CXX_FLAGS}")
message("link flags:    ${CMAKE_CXX_LINKER_FLAGS}")

add_compile_definitions(ARCH_64)
add_compile_definitions(LINUX)
```

As you can see, there are a few options:
1. `RELEASE` to specify a release build. This should be used if the binary is supposed to be run on the BBB.
2. `COVERAGE` to generate coverage information. This is used in CI.
3. `PEDANTIC` to generate warnings. This is on by default but can be turned off, for example for CI.

You can configure cmake with the desired values as follows:

```
$ cmake .. -DRELEASE=ON -DCOVERAGE=OFF -DPEDANTIC=ON
```

The default setup should be fine in most cases, though.

Additionally you can see that we add some more flags, namely `-pthread`, `-lpthread` and `-stdlib=libc++`. These tell the compiler and linker that we want to use the C++ standard library and [POSIX threads](https://man7.org/linux/man-pages/man7/pthreads.7.html).

Finally, we use CMake to insert macro definitions into the code. As of right now, these are required for successful compilation.

### Building the libraries

Then th

#### Eigen & rapidjson
