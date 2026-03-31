# Lumina Tasks

Please complete each task within the `main.cpp` file given in the task folder.

## Compile Instructions

Place the include folder and lib folder into the `Dependencies` folder to match the following:

```
Dependencies/
    include/
    lib/
```

### Linux/MacOS/MingGW

```sh
g++ -std=c++23 main.cpp -o main -I../Dependencies/include -L../Dependencies/lib -llumina
```

### Windows (MSVC)

```bat
cl.exe /std:c++latest /I"..\Dependencies\include" /Fe:"main.exe" "main.cpp" /link /LIBPATH:"..\Dependencies\lib" lumina.lib
```

## Printing in C++

```c++
std::cout << !!! THING TO PRINT !!! << std::endl;
```