## Windows (Mingw)

### Requirements:
- cmake of version 3.15 or higher
- mingw installed

### Build instructions
1. Navigate to the project directory
2. Create a new folder called "build" or something similar
3. Navigate to the build folder created in the previous step
4. To generate a makefile, run `cmake -G "MinGW Makefiles" ..`
5. To build the executable, run `mingw32-make`
6. You should now have a compiled executable in the build folder

## Windows (MSVC)

## Requirements:
- cmake of version 3.15 or higher
- visual studio installed

### Build instructions
1. Navigate to the project directory
2. Create a new folder called "build" or something similar
3. Navigate to the build folder created in the previous step
4. To generate a project file, run `cmake ..`
5. Open the generated visual studio project file
6. Select your desired target and build
7. You should now have a compiled executable

## Linux (GCC)

## Requirements:
- cmake of version 3.15 or higher
- GCC installed
- make installed

### Build instructions
1. Navigate to the project directory
2. Create a new folder called "build" or something similar
3. Navigate to the build folder created in the previous step
4. To generate a makefile, run `cmake ..`
5. To build an executable, run `make`
6. You should now have a compiled executable in the build folder