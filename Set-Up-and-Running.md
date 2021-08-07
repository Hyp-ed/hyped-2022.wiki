## Prerequesites

To run build and run our testing suite, you will need to first install CMake [https://cmake.org/install/](https://cmake.org/install/).

You also need [python2.7](https://www.python.org/downloads/release/python-2710/) (which you most likely already have). Currently, python3 is incompatible, so you do need an older version.

### OSX users
Can use homebrew; `brew install cmake`
### Linux/WSL
`sudo apt install cmake`
### Windows/Cygwin
1. open setup.exe for Cygwin installations
2. select `View->Full`
3. search `cmake`
4. select package `cmake: Cross-platform makefile generation system` in `Devel` category.
5. finish installation

Check CMake was installed by running `cmake --version`

Once installed the first time you execute the tests, it will install GTest for you.

# Overview

## TL;DR

From the base directory of `hyped-2021`;

* `make test` will run all tests specified in test/src/Test.files

* `make test-essential` will run all tests which aren't labeled as a Production test

* `make test-production` will run all production tests only. View the Production test wiki page for more info

* `make coverage` will run all tests **and** generate a code coverage report

  * If not already installed run ```git clone https://github.com/linux-test-project/lcov.git``` outside of HYPED repo. followed by `cd lcov` and `make install`. Consult the Coverage wiki page incase of missing modules errors.

* `make lintall` will run the linter over all your code

* `make static` will run the static tests 
  * (recommend to install cppcheck manually first, check static-test wiki for more info)

## Running The Tests

The HYPED repo is split into two sections; `/src` contains the source code, `/test/src` contains testing code.

To build the test suite, from the root of the repo, run `make test`. This compiles the source code into a library, unpacks and builds all the testing libraries; compiles the test files and runs our test suite.
