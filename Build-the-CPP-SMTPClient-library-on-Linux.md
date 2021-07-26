# Build the CPP-SMTPClient-library on Linux

When building CPP-SMTPClient-library as a standalone project, the typical workflow starts
with:
    
    mkdir build       # Create a directory to hold the build output.
    cd build
    cmake ..  		 # Generate native build scripts.

You can then build the project with the following command : 
   
    cmake --build .

The resulting library libsmtpclient.a should be created in that current folder (build).