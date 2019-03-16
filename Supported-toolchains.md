`basic_project` supports many toolchains. This page goes lists all of the supported toolchains and
their periphery at a high level. More details can be found on individual pages.

1. Package manager
2. Build system
3. Compilers and Standard Libraries
   1. GNU
   2. LLVM
   3. MSVC
   4. MSYS2
   5. clang-cl
4. Linkers
5. Code coverage
6. Compile-time analysis
7. Run-time analysis
8. Code formatting
9. Continuous integration
   1. Docker images
10. Default third-party libraries

# Package manager

`basic_project` uses [Conan] as its [package manager][pacman]. Conan provides documentation on [how
it can be installed][install-conan].

# Build system

`basic_project` uses [CMake] version at least 3.13 as a [build system][buildsystem] generator.
Kitware publish the [latest release] of CMake on their website for downloading, or you can install
the latest version of CMake using Python's package manager, pip:

```bash
python3 -m pip install cmake --user
```

# Compilers and Standard Libraries

The following table documents the supported compilers and the Standard Library implementations that
they support.

<table>
   <tr>
      <th>Compiler</th>
      <th><a href="https://gcc.gnu.org/onlinedocs/libstdc++/faq.html#faq.what">libstdc++-6</a></th>
      <th><a href="https://libcxx.llvm.org/">libc++</a></th>
      <th><a href="https://libcxx.llvm.org/">libc++</a> with MemorySanitizer</th>
   </tr>
   <tr>
      <td>GCC 5</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
   </tr>
   <tr>
      <td>GCC 6</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
   </tr>
   <tr>
      <td>GCC 7</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
   </tr>
   <tr>
      <td>GCC 8</td>
      <td>Yes</td>
      <td>No</td>
      <td>No</td>
   </tr>
   <tr>
      <td>Clang 4</td>
      <td>Yes</td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
   </tr>
   <tr>
      <td>Clang 5</td>
      <td>Yes</td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
   </tr>
   <tr>
      <td>Clang 6</td>
      <td>Yes</td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
   </tr>
   <tr>
      <td>Clang 7</td>
      <td>Yes</td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
   </tr>
   <tr>
      <td>Clang 8</td>
      <td>Yes</td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
      <td>Requires <a href="https://libcxxabi.llvm.org/">libc++abi</a></td>
   </tr>
   <tr>
      <td>MSVC 2017</td><td>No</td><td>No</td><td>No</td>
   </tr>
   <tr>
      <td>MSVC 2019</td><td>No</td><td>No</td><td>No</td>
   </tr>
   <tr>
      <td>MSYS2 GCC 5</td><td>Yes</td><td>No</td><td>No</td>
   </tr>
   <tr>
      <td>MSYS2 GCC 6</td><td>Yes</td><td>No</td><td>No</td>
   </tr>
   <tr>
      <td>MSYS2 GCC 7</td><td>Yes</td><td>No</td><td>No</td>
   </tr>
   <tr>
      <td>MSYS2 GCC 8</td><td>Yes</td><td>No</td><td>No</td>
   </tr>
</table>

## MSVC

`basic_project` theoretically supports [MSVC] 2017 and MSVC 2019. No testing has been made present.

## MSYS2

The 'supported' ABI is libstdc++-6 with [Structured Execption Handling][seh] and [POSIX
threads][pthread].

No testing has been made present, and testing this is a lower priority than testing MSVC.

## clang-cl

`basic_project` intends to eventually offer support for [clang-cl]. Integrating support is an even
lower priority than testing MSYS2 at present.

# Linkers

`basic_project` turns on [link-time optimisation][lto] when compiling in release modes by default.
As a result, your toolchain must support LTO in some fashion. When using a Unix-based system, both
[LLD] and recent versions of [gold] support LTO. Both supported versions of MSVC also support LTO.

# Code coverage

`basic_project` supports both [gcov] and LLVM [source-based code coverage][llvmsbcc].

# Compile-time analysis

`basic_project` integrates [clang-tidy] into the build process. When you compile your program,
clang-tidy is run. If any problems are identified, then the build will fail. The
[clang-tidy checks][checks] page documents all of the checks that are enabled by default.

# Run-time analysis

Assuming that you have the required libraries installed, `basic_project` supports many LLVM
sanitisers, including:

* [AddressSanitizer]
* [ThreadSanitizer]
* [MemorySanitizer]
* [UndefinedBehaviorSanitizer]
* [DataFlowSanitizer]
* [LeakSanitizer]
* [ControlFlowIntegrity]
* [SafeStack]
* [ShadowCallStack]

To enable an effective subset of sanitisers, please read the [working with sanitisers][wws] page.

# Code formatting

`basic_project` provides a `.clang-format` file that can immediately be used with [clang-format] 8
and later. There is also a pre-push [Git hook][hook] that can prevent pushing to a remote unless the
code is formatted according to the prescribed style.

# Continuous integration

TODO

## Docker images

TODO

# Default third-party libraries

TODO

[AddressSanitizer]:https://clang.llvm.org/docs/AddressSanitizer.html
[buildsystem]: https://en.wikipedia.org/wiki/Build_automation
[checks]: https://cjdb.com.au/404
[ControlFlowIntegrity]: https://clang.llvm.org/docs/ControlFlowIntegrity.html
[clang-cl]: https://clang.llvm.org/docs/UsersManual.html#clang-cl
[clang-format]: https://clang.llvm.org/docs/ClangFormat.html
[clang-tidy]: https://clang.llvm.org/extra/clang-tidy/
[CMake]: https://cmake.org/
[Conan]: https://docs.conan.io/en/latest/introduction.html
[DataFlowSanitizer]: https://clang.llvm.org/docs/DataFlowSanitizer.html
[install-conan]: https://docs.conan.io/en/latest/installation.html
[gcov]: https://gcc.gnu.org/onlinedocs/gcc/Gcov.html
[gold]: https://en.wikipedia.org/wiki/Gold_(linker)
[hook]: https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks
[LeakSanitizer]: https://clang.llvm.org/docs/LeakSanitizer.html
[lld]: https://lld.llvm.org/
[llvmsbcc]: https://clang.llvm.org/docs/SourceBasedCodeCoverage.html
[lto]: https://llvm.org/docs/LinkTimeOptimization.html
[MemorySanitizer]: https://clang.llvm.org/docs/MemorySanitizer.html
[MSYS2]: https://www.msys2.org/
[MSVC]: https://visualstudio.microsoft.com/
[origin]: https://clang.llvm.org/docs/MemorySanitizer.html#origin-tracking
[pacman]: https://en.wikipedia.org/wiki/Package_manager
[pthread]: https://en.wikipedia.org/wiki/POSIX_Threads
[seh]: https://en.wikipedia.org/wiki/Microsoft-specific_exception_handling_mechanisms#SEH
[SafeStack]: https://clang.llvm.org/docs/SafeStack.html
[ShadowCallStack]: https://clang.llvm.org/docs/ShadowCallStack.html
[ThreadSanitizer]: https://clang.llvm.org/docs/ThreadSanitizer.html
[UndefinedBehaviorSanitizer]: https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html
[wws]: https://cjdb.com.au/404
