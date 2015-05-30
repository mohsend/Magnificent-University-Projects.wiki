Easiest way to compile in *nix (Linux, OS X, freeBSD,...) is using [GCC](GNU-Compiler-Collection). after [installing GCC](Install-GCC), to compile run this command in terminal:
```bash
g++ "code_file.cpp"
```
But i recommend using ```-Wall``` flag to see more warnings and errors for sloppy codes. like this:
```bash
g++ -Wall "code_file.cpp"
```
For example lets compile ```hello_func.cpp```.
first head to the working directory. like this:
```bash
cd projects/Magnificent-University-Projects/101-Fundamentals/
```
then compile!
```bash
g++ -Wall "hello_func.cpp"
```
all done! to run the executable just type the path of the executable. if it's in the same directory as the current path of terminal, you can run it like this:
```bash
./a.out
```
the dot means the current directory, and ```a.out``` is the name of our executable.

if you want to give your executable an specific name, use the ```-o``` flag:
```bash
g++ -Wall -o "test" "hello_func.cpp"
```
and to run:
```bash
./test
```
