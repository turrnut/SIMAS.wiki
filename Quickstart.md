# SIMAS Quickstart
Welcome to the SIMAS programming language!
SIMAS stands for **Sim**ple **As**sembly, a programming language with a syntax inspired heavily by Assembly. <br>
SIMAS code, in files ending in `.simas`, compiles to `.csa` bytecode, which stands for **C**ompiled **S**imple **A**ssembly, which is then execued by the SIMAS runtime environment. <br>
There are 3 basic types in SIMAS: [`bool`](https://github.com/turrnut/simas/wiki/bool), [`num`](https://github.com/turrnut/simas/wiki/num) and [`str`](https://github.com/turrnut/simas/wiki/str)<br>
Each line of SIMAS starts with an instruction, followed by zero or more operands. Instructions and types are case-insensitive, and everything else are case-sensitive<br>
To get started, download the latest release from the [release page](https://github.com/turrnut/simas/releases/), or `git clone` it locally and build it.
It is recommended that you add both the executable `simasc`(compiler) and `simas`(runtime environment) to your PATH.<br><br>
> [!TIP]
> If you're using Visual Studio Code(VS Code), you can install the [SIMAS Language Support](https://marketplace.visualstudio.com/items?itemName=turrnut.simas-vscode-extension) Extension for syntax highlighting and code completion

## 1.Hello World!
run `simas init myProject` in your command line, and you should see a project called myProject initialized, with some default this SIMAS code generated:
```simas
PRINTC Hello World!;
```
> [!NOTE]
> It is case-insensitive for instructions(like `printc`) and data types. But for everything else, capitalization matters.
> By convention, it is good practice to all-caps your instructions and data types.
>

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
## 2. Basic Operations

Let's explore some basic operations in SIMAS.

**Variables and Assignment:**

* **Declaring a Variable:** In SIMAS, you don't explicitly declare variable types. You can simply assign a value to a variable, and its type will be inferred.

* **Example:**

```simas
set num myNumber 10; 
```

This line declares a variable named `myNumber` and assigns the integer value `10` to it.

**Arithmetic Operations:**

* SIMAS supports basic arithmetic operations:

    * `add`: Adds two numbers.
    * `sub`: Subtracts two numbers.
    * `mul`: Multiplies two numbers.
    * `div`: Divides two numbers.

* **Example:**

```simas
set num result 3;
add num result 5;
print result; 
```

This code will:
1. Calculate `5 + 3` and store the result (8) in the `result` variable.
2. Print the value of `result` to the console.
> [!CAUTION]
> Please put one space and one space only between operands and instructions, as well as between operands themselves. If more than one space is entered, unexpected behavior might occur

## 3. Print statements
There are a few different types of print statements in SIMAS
1. `print`
This prints a variable. Example:
```
set str myName Aarik;
print myName;
```
2. `println`
This prints a new line. Example:
```
println;
```

3. `printc`
This prints a constant. Example:
```
printc Hello!;
printc 10;
printc false;
```

4. `prints`
This prints a space. Example:
```
prints;
```

## 4. Comments
Comments are ignored by the SIMAS runtime. They are designed for humans to read code easier. On SIMAS, comments are single-lined and starts with `@` and ends with `;`
```simas
@ This is a comment;
```

## 5. Please
If you want to be polite to SIMAS, you can optionally add the keyword `PLEASE`(case-insensitive) in front of any instruction.
```simas
please printc Hello;
```
Does the exact same thing as
```simas
printc Hello;
```
> [!IMPORTANT]
> `please` doesn't do anything, but it does make you a more polite programmer.
> It is very important to be polite to everyone.
>

## 6. Where do we go from here?
This Quickstart is just the tip of the massive SIMAS iceberg. If you want to learn more, you can:
1. read the [README.md](https://github.com/turrnut/simas/blob/main/README.md)
2. contribute by open an [issue](https://github.com/turrnut/simas/issues) or a [pull request](https://github.com/turrnut/simas/pulls)
3. explore the rest of the wiki
<br>
Lastly, if you enjoyed SIMAS, please consider starring this repo. Thanks!