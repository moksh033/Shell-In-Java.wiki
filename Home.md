# Shell-In-Java

A lightweight POSIX-style command shell built with Java 25.

## Features

- Built-in commands: `cd`, `pwd`, `echo`, `type`, and `exit`
- External command execution through the system `PATH`
- Quoted arguments and escaping
- Output redirection with `>`, `>>`, `1>`, and `1>>`
- Error redirection with `2>` and `2>>`
- Tab autocomplete on Linux, macOS, and WSL
- Windows PowerShell support with normal line input
- Standalone executable JAR

## Requirements

- Java 25 or newer
- Maven 3.9+ when building from source

## Run the JAR

Download `Shell-In-Java.jar` from the Releases page and run:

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

## Launchers

Windows PowerShell:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\run.ps1
```

Linux, macOS, or WSL:

```bash
chmod +x run.sh
./run.sh
```

## Available Commands

### `cd`

Change the current directory:

```text
cd Documents
cd ..
cd /tmp
```

### `pwd`

Print the current working directory:

```text
pwd
```

### `echo`

Print text:

```text
echo Hello
echo "Hello World"
echo 'Hello World'
```

### `type`

Check whether a command is built-in or external:

```text
type echo
type cd
type ls
type unknown-command
```

### `exit`

Close the shell:

```text
exit
```

On Linux, macOS, or WSL, `Ctrl+D` also exits when the input line is empty.

## External Commands

Commands that are not built-ins are searched for in `PATH` and executed with Java's `ProcessBuilder`.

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

## Redirection

Overwrite standard output:

```text
echo Hello > output.txt
pwd 1> location.txt
```

Append standard output:

```text
echo Another line >> output.txt
pwd 1>> locations.txt
```

Redirect standard error:

```text
unknown-command 2> errors.txt
cat missing-file.txt 2>> errors.txt
```

## Quoting and Escaping

```text
echo 'Hello World'
echo "Hello World"
echo Hello\ World
echo "She said \"Hello\""
```

## Autocomplete

On Linux, macOS, and WSL, press `Tab` to autocomplete built-in commands and executable commands.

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

## Repository

https://github.com/moksh033/Shell-In-Java
