# SIMAS Quickstart
Welcome to the SIMAS programming language!
SIMAS stands for **Sim**ple **As**sembly, a programming language with a syntax inspired heavily by Assembly. <br>
SIMAS code, in files ending in `.simas`, compiles to `.csa` bytecode, which stands for **C**ompiled **S**imple **A**ssembly, which is then execued by the SIMAS runtime environment. <br>
To get started, download the latest release from the [release page](https://github.com/turrnut/simas/releases/), or `git clone` it locally and build it.
It is recommended that you add both the executable `simasc`(compiler) and `simas`(runtime environment) to your PATH.
## 1.Hello World!
run `simas init myProject` in your command line, and you should see a project called myProject initialized, with some default this SIMAS code generated:
```simas
PRINTC Hello World!;
```
Alternatively, you can just create a file with the contents above. <br>
To run it, enter the following in your command line:
```
simasc Main.simas
```
This should compile your `.simas` file into a `.csa` file. If you created your own file instead of using `simas init`, just replace `Main.simas` with whatever your filename is.<br>
Now, to execute the bytecode, type in the following:
```
simas Main.csa
```
Again replace `Main.csa` with the name of your generated `.csa` file. It should print `Hello, World!`.<br>
Use the same process to execute any SIMAS programs in the future.<br>
Congrats! You just wrote your first SIMAS program!