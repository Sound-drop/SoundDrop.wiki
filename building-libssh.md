### Clone libssh GitHub Repo into lib directory
```
git clone https://git.libssh.org/projects/libssh.git libssh
```

### Make build directory in libssh directory and go into it
```
mkdir build
cd build
```

### Run cmake
```
cmake ..
```

### Run make
```
make
```

### Additions to our Makefile for linking the libssh library to the program build
```
LIBSSH_STATIC_LIB = $(LIBRARY_SRC)/libssh/build/src/libssh.dylib # same as static
LIBSSH_INCLUDE_DIR = $(LIBRARY_SRC)/libssh/include
```
Add each to INCLUDES and STATIC_LIBS, respectively.
Seen here: https://github.com/Sound-drop/SoundDrop/blob/master/Makefile