## Introduction

For users that are already familiar with CMake, the project should be easy to build once the required dependencies have been installed and the repository has been cloned with all the submodules. No special steps are required for the configure and build steps.

Project options have been grouped under the `ZEEK` prefix and will show up in configuration tools such as `ccmake` and `cmake-gui`.

It is also possible to run the following script to configure, build, test and generate the binary packages directly: `scripts/build_release.sh`. (Note that this will install package dependencies automatically, and hence requires root permissions).

## Obtaining the source code

Clone the repository along with all the necessary submodules: `git clone https://github.com/zeek/zeek-agent --recursive`

If the repository has already been cloned without `--recursive` (or if the repository is being updated with new commits), then the submodules can be updated again with the following commands:

```
git submodule sync --recursive
git submodule update --init --recursive
```

## Building with the system compiler, without osquery (standalone)

This is a lightweight, standalone build of Zeek Agent. Make sure that both the system compiler and C++ library support C++17 (Ubuntu 19.10 is recommended). The generated binaries and packages are not redistributable as they will depend on system libraries.

Make sure the following packages are installed:

* libssl-dev

**Configure and build zeek-agent**

```
mkdir build && cd build

cmake -DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo -DZEEK_AGENT_ENABLE_INSTALL:BOOL=ON -DZEEK_AGENT_ENABLE_TESTS:BOOL=ON /path/to/source

cmake --build . -j $(($(nproc)+1))
```

You will find the compiled binary in `build/zeek-agent`. 

**Run the tests**

```
cmake --build . --target zeek_agent_tests
```

## Building with the osquery-toolchain, without osquery (standalone)

This is a lightweight, standalone build of Zeek Agent that generates static, redistributable binaries and packages that will work on any distribution that ships glibc >= 2.12 (CentOS 6/Ubuntu 16.04 and above). For this build type, there are no dependencies other than the osquery toolchain. Since the toolchain is self-contained, this build procedure should work fine on any recent distribution - but only Ubuntu 18.10 is officially supported.

Acquire the toolchain from the [osquery-toolchain release page](https://github.com/osquery/osquery-toolchain/releases) and extract it to, e.g., `/opt/osquery-toolchain`.

**Configure and build zeek-agent**

```
mkdir build && cd build

cmake -DCMAKE_BUILD_TYPE:STRING=RelWithDebInfo -DZEEK_AGENT_TOOLCHAIN_PATH:PATH=/opt/osquery-toolchain -DZEEK_AGENT_ENABLE_INSTALL:BOOL=ON -DZEEK_AGENT_ENABLE_TESTS:BOOL=ON /path/to/source

cmake --build . -j $(($(nproc)+1))
```

You will find the compiled binary in `build/zeek-agent`.

**Run the tests**

```
cmake --build . --target zeek_agent_tests
```

## Building with the osquery-toolchain, with osquery

This is the full build of Zeek Agent with osquery integration, and the recommended way of generating binaries and packages. There are no dependencies other than osquery and its toolchain. Generated binaries and packages are redistributable, and will work on any distribution that ships glibc >= 2.12 (CentOS 6/Ubuntu 16.04 and above). Since the toolchain is self-contained, this build procedure should work fine on any recent distribution - but only Ubuntu 18.10 is officially supported.

The first step is to configure and build osquery, using the [official osquery build guide](https://osquery.readthedocs.io/en/latest/development/building). Once you have built osquery, proceed with the following steps.

**Link the Zeek Agent folder inside the osquery source tree**

```
ln -s /path/to/zeek-agent/source/folder /path/to/osquery/source/folder/external/extension_zeek-agent
```

**Update the CMake configuration, from within the osquery build folder**

```
cmake -DZEEK_AGENT_ENABLE_INSTALL:BOOL=ON -DZEEK_AGENT_ENABLE_TESTS:BOOL=true /path/to/osquery/source/folder
```

**Build Zeek Agent (likewise from within the osquery build folder)**

```
cmake --build . -j $(($(nproc)+1))
```

You will find the compiled binary in `build/external/extension_zeek-agent/zeek-agent`. 

**Run the tests**

```
cmake --build . --target zeek_agent_tests
```


## Creating packages

Once Zeek Agent has already been configured and built, the packaging project can be used to generate packages. The `rpm` and `dpkg` binaries are required to generate RPM and DEB packages, and if they are not present those formats will be automatically disabled. The TGZ output is always enabled and will generate a .tar.gz package file.

**Install Zeek Agent**

```
cd build_folder

mkdir install
export DESTDIR="$(realpath install)"

cmake --build . --target install
```

**Configure the packaging project**

```
mkdir package_build && cd package_build

cmake -DZEEK_AGENT_INSTALL_PATH:PATH="${DESTDIR}" /path/to/zeek-agent/source/packaging
```

**Generate the packages**

```
cmake --build . --target package
```
