# WORK IN PROGRESS

An important part of `basic_project` is to offer support for easily adding third-party libraries to
your project.

# Default third-party libraries

By default, `basic_project` supports:

* range-v3 (v1.0-beta)
* doctest (v2.2.0)
* Boost (v1.69.0)

# Adding third-party libraries

Adding new libraries to your project is a short process.

1. Find your package. Many packages can be found in the [Bintray Conan Centre][bintray-conan].
2. Add the package's remote to [`config/conan/remotes.txt`][basic-project-remotes].
   1. You will need to provide a remote name and the remote's URL.
   2. On Bintray, you can get this by pressing the package's _Set Me Up!_ button.
3. Add the package's reference to the list of packages assigned to the `requires` member.
4. 

# Removing third-party libraries

Your project might not need to use one or more of the default libraries. Keeping them there doesn't
hurt anyone, but it might slow down your `conan install` times if one of the packages isn't
pre-built (e.g. Boost 1.69.0 on clang-8*), which will impact your continuous integration round-trip
time.

[basic-project-remotes]: https://github.com/cjdb/basic_project/blob/master/config/conan/remotes.txt
[bintray-conan]: https://bintray.com/conan/conan-center
