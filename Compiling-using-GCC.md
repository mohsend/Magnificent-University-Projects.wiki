Easiest way to compile in *nix (Linux, OS X, freeBSD,...) is using [GCC](GNU-Compiler-Collection). after [installing GCC](Install-GCC), to compile run this command in terminal:
```bash
g++ -o "executable_name" "code_file.cpp"
```
But i recommend using ```-Wall``` flag to see more warnings and errors for sloppy codes. like this:
```bash
g++ -Wall -o "executable_name" "code_file.cpp"
```
For example lets compile ```hello_func.cpp```.
first head to the working directory. like this:
```bash
cd projects/cpp-examples/mabani/
```
then compile!
```bash
g++ -Wall -o "test" "hello_func.cpp"
```
all done! to run the executable just type the path of the executable. if it's in the same directory as the current path of terminal, you can run it like this:
```bash
./test
```
the dot means the current directory, and ```test``` is the name of our executable.