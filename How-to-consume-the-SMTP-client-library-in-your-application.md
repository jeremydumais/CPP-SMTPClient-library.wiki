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

## Method 2 - Fetching the Library with Conan

The easiest and most scalable way to integrate the CPP-SMTPClient-library into
your project is by using the [Conan package manager](https://conan.io/]). Conan simplifies dependency
management and ensures that the right versions of your libraries are retrieved
and integrated automatically.

### 📦 Step 1: Ensure Conan is installed on your system

If you haven't already, install Conan:

```bash
pip install conan
```

Then, initialize your Conan profile:

```bash
conan profile detect --force
```

### 🔧 Step 2: Add cpp-smtpclient-library as a dependency to your project.
Create or update your conanfile.txt or conanfile.py in your project folder. Here’s how to do it with conanfile.txt:

```ini
[requires]
cpp-smtpclient-library/1.1.10

[generators]
CMakeDeps
CMakeToolchain
```

Or if you're using conanfile.py:

```python
from conan import ConanFile

class MyProjectConan(ConanFile):
    name = "myproject"
    version = "1.0"
    settings = "os", "compiler", "build_type", "arch"
    requires = "cpp-smtpclient-library/1.1.10"
    generators = "CMakeDeps", "CMakeToolchain"
```

### ⚙️ Step 3: Install Dependencies
Run the following command in your project root to install the required packages:

```bash
conan install . --output-folder=build --build=missing
```

💡 This downloads the cpp-smtpclient-library and generates the necessary configuration files for CMake.

By default, Conan installs dependencies using the Release build type. To ensure compatibility, you should also configure your CMake project to build in Release mode.

If you're building your project in Debug mode (for example, during development or when debugging), make sure to also install the Conan dependencies in Debug mode to avoid mismatched binaries.

⚠️ Mixing build types (e.g., linking Debug and Release binaries) can lead to undefined behavior, linker errors, or crashes. Always match the build type between your application and the libraries it depends on.

### 🛠️ Step 4: Configure Your CMakeLists.txt
In your top-level CMakeLists.txt, link against the library like this:

```cmake
cmake_minimum_required(VERSION 3.15)
project(myproject)

# Enable CMake toolchain integration
include(${CMAKE_BINARY_DIR}/conan_toolchain.cmake)

# Add your source files
add_executable(myproject main.cpp)

# Link against the SMTP client library
find_package(smtpclient CONFIG REQUIRED)
target_link_libraries(myproject PRIVATE smtpclient::smtpclient)
```

✅ You're All Set!
Now you can use the SMTPClient and related classes in your application as usual. This method ensures you always get the correct version of the library and is ideal for CI/CD pipelines or team projects.

---

## Method 3 - Incorporating Into An Existing CMake Project (Without installing)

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
