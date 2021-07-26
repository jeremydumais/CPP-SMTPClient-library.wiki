# Build the CPP-SMTPClient-library on Windows

When building CPP-SMTPClient-library as a standalone project, the typical workflow starts
with:
    
    mkdir build
    cd build
<br/>

## Release mode
### 64 bits (x64)

    cmake ..  		
    cmake --build . --config Release

### 32 bits (x86)

    cmake -DCMAKE_GENERATOR_PLATFORM=Win32 -DCMAKE_BUILD_TYPE=Release -T host=x86 ..  		 
    cmake --build . --config Release
<br/>

## Debug mode
### 64 bits (x64)

    cmake -DCMAKE_BUILD_TYPE=Debug ..  		
    cmake --build .

### 32 bits (x86)

    cmake -DCMAKE_GENERATOR_PLATFORM=Win32 -DCMAKE_BUILD_TYPE=Debug -T host=x86 ..  		 
    cmake --build .

The resulting library smtpclient.dll should be created in the folder build\Debug or build\Release depending on the build mode you have chosen.

# 

You can also build the project using Visual Studio, just click File -> Open -> Folder... 
and the select the folder where you have downloaded CPP-SMTPClient-library. 
You can then build the project using Visual Studio.