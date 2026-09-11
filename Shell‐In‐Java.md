# Shell-In-Java

A lightweight POSIX-style command shell built with Java 25.

## Features

- Built-in commands
- External command execution
- Quoted arguments
- Escape characters
- Output redirection
- Error redirection
- Tab autocomplete on Linux, macOS, and WSL
- Windows PowerShell support

## Requirements

- Java 25 or newer
- Maven 3.9+ for building from source

## Run the JAR

Download `Shell-In-Java.jar` from the Releases page.

### Windows PowerShell

```powershell
java -jar .\Shell-In-Java.jar
```

### Linux, macOS, or WSL

```bash
java -jar Shell-In-Java.jar
```

## Build From Source

```bash
git clone https://github.com/moksh033/Shell-In-Java.git
cd Shell-In-Java
mvn clean package -Ddir=target/Shell-In-Java-build
java -jar target/Shell-In-Java-build/Shell-In-Java.jar
```

## Windows Launcher

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\run.ps1
```

## Linux, macOS, or WSL Launcher

```bash
chmod +x run.sh
./run.sh
```

## Available Built-in Commands

### `cd`

Changes the current directory.

```text
cd directory
cd ..
cd /path/to/directory
```

Examples:

```text
cd Documents
cd ..
cd /tmp
```

### `pwd`

Prints the current working directory.

```text
pwd
```

Example:

```text
$ pwd
/home/user/Shell-In-Java
```

Redirect the output to a file:

```text
pwd > current-directory.txt
pwd >> directories.txt
```

### `echo`

Prints text to the terminal.

```text
echo Hello
echo "Hello World"
echo 'Hello World'
```

Examples:

```text
echo Hello from Shell-In-Java
echo "This is a quoted message"
echo "Hello" > message.txt
echo "Another line" >> message.txt
```

### `type`

Checks whether a command is a shell built-in or an external executable.

```text
type command
```

Examples:

```text
type echo
type cd
type pwd
type ls
type java
type unknown-command
```

Possible output:

```text
echo is a shell builtin
ls is /usr/bin/ls
unknown-command: not found
```

### `exit`

Closes the shell.

```text
exit
```

You can also press `Ctrl+D` on Linux, macOS, or WSL.

## External Commands

Commands that are not built-ins are searched for in the system `PATH` and executed as external programs.

Examples:

```text
ls
dir
java -version
mvn -version
whoami
date
cat file.txt
```

The available external commands depend on the operating system and your `PATH`.

## Redirection

### Standard Output

Overwrite a file:

```text
echo Hello > output.txt
pwd > location.txt
ls > files.txt
```

Append to a file:

```text
echo Another line >> output.txt
pwd >> location.txt
```

### Standard Error

Redirect error output:

```text
unknown-command 2> errors.txt
cat missing-file.txt 2> errors.txt
```

Append error output:

```text
unknown-command 2>> errors.txt
```

### Explicit Standard Output

These commands are equivalent:

```text
echo Hello > output.txt
echo Hello 1> output.txt
```

These commands append output:

```text
echo Hello >> output.txt
echo Hello 1>> output.txt
```

### Combined Examples

```text
echo Hello > output.txt
echo World >> output.txt
cat missing.txt 2> errors.txt
type java > command-info.txt
pwd >> locations.txt
```

## Quoting and Escaping

Single quotes preserve text literally:

```text
echo 'Hello World'
```

Double quotes group words together:

```text
echo "Hello World"
```

Escape special characters with a backslash:

```text
echo Hello\ World
echo "She said \"Hello\""
```

## Autocomplete

On Linux, macOS, and WSL, press `Tab` to autocomplete:

- Built-in commands
- Executable commands
- File or command names available in `PATH`

Native Windows PowerShell uses normal line input and does not provide raw terminal autocomplete.

## Project Structure

```text
src/main/java/
├── Main.java
└── shell/
    ├── Shell.java
    ├── autocomplete/
    ├── command/
    ├── environment/
    ├── io/
    ├── parser/
    ├── process/
    └── terminal/
```

## Internal Flow

1. `Main.java` reads input from the user.
2. `Shell.java` identifies the command.
3. `Parser.java` processes arguments, quotes, escaping, and redirection.
4. Built-in commands execute directly.
5. External commands run through Java's `ProcessBuilder`.
6. JNA provides POSIX terminal support for raw input and autocomplete.

## Example Session

```text
$ pwd
/home/user/Shell-In-Java

$ echo Hello
Hello

$ type echo
echo is a shell builtin

$ type ls
ls is /usr/bin/ls

$ echo First line > output.txt
$ echo Second line >> output.txt
$ cat output.txt
First line
Second line

$ cd ..
$ pwd
/home/user

$ exit
```

## Platform Notes

Linux, macOS, and WSL provide the best shell experience with raw terminal input and autocomplete.

Windows supports command execution through PowerShell with normal line-based input.

## Repository

https://github.com/moksh033/Shell-In-Java
