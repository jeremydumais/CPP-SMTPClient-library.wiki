# How to consume the CPP-SMTPClient-library in your application

## Method 1 - Find the CPP-SMTPClient-library that was previously installed

Once the library has been compiled and installed, you can use it in your own
application by using using find_package().

Example of CMakeLists.txt or your project that will consume the CPP-SMTPClient-library:

```cmake
cmake_minimum_required(VERSION 3.16)

project("SimpleClientApp" C CXX)
find_package(smtpclient REQUIRED)
set(CMAKE_CXX_STANDARD 17)

add_executable(simpleclientapp main.cpp)
target_link_libraries(simpleclientapp smtpclient::smtpclient)
```

---

## Method 2 - Incorporating Into An Existing CMake Project (Without installing)

If you want to use CPP-SMTPClient-library in a project which already uses CMake, then a more
robust and flexible approach is to build CPP-SMTPClient-library as part of that project directly.
This is done by making the CPP-SMTPClient-library source code available to the main build
and adding it using CMake's `add_subdirectory()` command. This has the
significant advantage that the same compiler and linker settings are used
between CPP-SMTPClient-library and the rest of your project, so issues associated with using
incompatible libraries (eg debug/release), etc. are avoided. This is
particularly useful on Windows. Making CPP-SMTPClient-library's source code available to the
main build can be done a few different ways:

*   Download the CPP-SMTPClient-library source code manually and place it at a known
    location. This is the least flexible approach and can make it more difficult
    to use with continuous integration systems, etc.
*   Embed the CPP-SMTPClient-library source code as a direct copy in the main project's
    source tree. This is often the simplest approach, but is also the hardest to
    keep up to date. Some organizations may not permit this method.
*   Add CPP-SMTPClient-library as a git submodule or equivalent. This may not always be
    possible or appropriate. Git submodules, for example, have their own set of
    advantages and drawbacks.
*   Use CMake to download CPP-SMTPClient-library as part of the build's configure step. This
    is just a little more complex, but doesn't have the limitations of the other
    methods.

The last of the above methods is implemented with a small piece of CMake code in
a separate file (e.g. `CMakeLists.txt.in`) which is copied to the build area and
then invoked as a sub-build _during the CMake stage_. That directory is then
pulled into the main build with `add_subdirectory()`. For example:

New file `CMakeLists.txt.in`:

```cmake
cmake_minimum_required(VERSION 3.10)

project(smtpclientlibrary-download NONE)

include(ExternalProject)
ExternalProject_Add(smtpclientlibrary
  GIT_REPOSITORY    https://github.com/jeremydumais/CPP-SMTPClient-library.git
  GIT_TAG           master
  SOURCE_DIR        "${CMAKE_CURRENT_BINARY_DIR}/smtpclientlibrary-src"
  BINARY_DIR        "${CMAKE_CURRENT_BINARY_DIR}/smtpclientlibrary-build"
  CONFIGURE_COMMAND ""
  BUILD_COMMAND     ""
  INSTALL_COMMAND   ""
  TEST_COMMAND      ""
)
```

Existing build's `CMakeLists.txt`:

```cmake
# Download and unpack smtpclientlibrary at configure time
configure_file(CMakeLists.txt.in smtpclientlibrary-download/CMakeLists.txt)
execute_process(COMMAND ${CMAKE_COMMAND} -G "${CMAKE_GENERATOR}" .
  RESULT_VARIABLE result
  WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/smtpclientlibrary-download )
if(result)
  message(FATAL_ERROR "CMake step for smtpclientlibrary failed: ${result}")
endif()
execute_process(COMMAND ${CMAKE_COMMAND} --build .
  RESULT_VARIABLE result
  WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/smtpclientlibrary-download )
if(result)
  message(FATAL_ERROR "Build step for smtpclientlibrary failed: ${result}")
endif()

#Add smtpclientlibrary directly to our build. This defines
#the smtpclient target.
add_subdirectory(${CMAKE_CURRENT_BINARY_DIR}/smtpclientlibrary-src
                 ${CMAKE_CURRENT_BINARY_DIR}/smtpclientlibrary-build
                 EXCLUDE_FROM_ALL)

include_directories(${CMAKE_CURRENT_BINARY_DIR}/smtpclientlibrary-src/src)

# If you are on Windows, uncomment the 2 following lines:
#include_directories($ENV{OPENSSL_INCLUDE_DIR})
#link_directories($ENV{OPENSSL_CRYPTO_LIBRARY})

# Now simply link against smtpclient as needed. Eg
add_executable(example example.cpp)
target_link_libraries(example smtpclient)
```
