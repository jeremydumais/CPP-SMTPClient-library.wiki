# Build the CPP-SMTPClient-library on macOS

## 1 - Getting OpenSSL dependency

In order to build the CPP-SMTPClient-Library, you will need the OpenSSL
development package.

### Using Brew

Here is how you can install OpenSSL by using Brew:

```bash
brew install openssl
```

## 2 - Getting the CPP-SMTP-Library source code

Navigate to the folder where you want the solution to be and then enter the
following command:

```bash
git clone https://github.com/jeremydumais/CPP-SMTPClient-library.git
```

## 3 - Preparing the build folder

When building CPP-SMTPClient-library as a standalone project, the typical
workflow starts with:

```bash
cd CPP-SMTPClient-library
mkdir build
cd build
```

## 4 - Configuration and generation

The next step is to configure and generate project files. Enter one of the
following command depending on the version and the mode you want:

### Release mode

```bash
cmake ..
```

### Debug mode

```bash
cmake -DCMAKE_BUILD_TYPE=Debug ..
```

### Static library

By default the library is build as dynamic, meaning the library will be stored
in a separate file (.so file extension).

If you want to build the library as static you need to turn off the CMake flag
BUILD_SHARED_LIBS.

```bash
cmake -DBUILD_SHARED_LIBS=OFF ..
```

### Including unit tests

The library unit tests will not be built by default. To include them just add
the BUILD_TESTING=ON to the configure command.

```bash
cmake -DBUILD_TESTING=ON ..
```

### Troubleshooting OpenSSL folders and library files

During the configuration and generation phase you will see if CMake was able
to find OpenSSL or not.

See below an example of resulting configuration and generation. The OpenSSL
important lines are in bold.

> -- The C compiler identification is AppleClang 16.0.0.16000026<br>
-- The CXX compiler identification is AppleClang 16.0.0.16000026<br>
-- Detecting C compiler ABI info<br>
-- Detecting C compiler ABI info - done<br>
-- Check for working C compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/cc - skipped<br>
-- Detecting C compile features<br>
-- Detecting C compile features - done<br>
-- Detecting CXX compiler ABI info<br>
-- Detecting CXX compiler ABI info - done<br>
-- Check for working CXX compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ - skipped<br>
-- Detecting CXX compile features<br>
-- Detecting CXX compile features - done<br>
**-- Found OpenSSL: /opt/homebrew/lib/libcrypto.dylib (found version "3.4.1")<br>**
-- clang-tidy not found.<br>
-- Performing Test HAS_CXX14_FLAG<br>
-- Performing Test HAS_CXX14_FLAG - Success<br>
-- Performing Test HAS_CXX17_FLAG<br>
-- Performing Test HAS_CXX17_FLAG - Success<br>
-- Performing Test HAS_CXX20_FLAG<br>
-- Performing Test HAS_CXX20_FLAG - Success<br>
-- WARNING: building release version!<br>
-- Configuring done<br>
-- Generating done<br>
-- Build files have been written to: /home/jed/CPP-SMTPClient-library/build<br>

If for some reasons OpenSSL was not found correctly, you can provide your
folders and library files via the following CMake variables:
- OPENSSL_ROOT_DIR
- OPENSSL_INCLUDE_DIRECTORY
- OPENSSL_LIBRARY_DIRECTORY
- OPENSSL_CRYPTO_LIBRARY
- OPENSSL_SSL_LIBRARY

Ex:
```bash
cmake -DOPENSSL_INCLUDE_DIRECTORY=/opt/homebrew/include -DOPENSSL_LIBRARY_DIRECTORY=/opt/homebrew/lib -DOPENSSL_CRYPTO_LIBRARY=crypto -DOPENSSL_SSL_LIBRARY=ssl ..
```

## 5 - Building the library

### Release mode

```bash
cmake --build . --config Release
```

### Debug mode

```bash
cmake --build . --config Debug
```

The resulting library libsmtpclient.dylib should be created in that current folder (build).

## 6 - Installing the library

From the build folder run the following command :

```bash
sudo make install
```

The next step is to consume the library from your own solution.
Follow this guide to for more information:
[How to consume the CPP-SMTP-Library in your application](https://github.com/jeremydumais/CPP-SMTPClient-library/wiki/How-to-consume-the-SMTP-client-library-in-your-application.md)


If you want to uninstall the library, simply run the following command:

```bash
sudo make uninstall
```

