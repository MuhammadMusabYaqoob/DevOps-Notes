# Linux Notes

- What is Operating System(OS)?

  > An operating system manages hardware resources such as CPU, RAM, storage and network devices. It also allows applications to use these resources without having to control the hardware directly. **`e.g`** Windows, macOS, Linux, Android  
  > **Linux is not simply another version of Windows.**  
  > Linux technically refers to the kernel.

- What is kernal(Linux)?

  > The kernel is the core that talks to the CPU, memory, disks and network.  
  > The kernel is the central component of an operating system.  
  > It manages communication between software and hardware.  
  > The kernel is one essential component, but you need many other components to create a usable system. This brings us to `Linux distributions`.

- What is Distribution? > A Linux distribution is a collection of software built around the Linux kernel.  
   > A distribution ("distro") is the kernel plus everything else you need: tools, a desktop, an installer and a
  software store. Ubuntu is one of the most popular distros. Others include Debian, Fedora, Red Hat
  Enterprise Linux and Rocky Linux.  
  `Ubuntu:`It uses the Linux kernel and provides a complete operating system environment.

- What is WSL?

  > `WSL:` The platform that allows Windows to run Linux environments.

- Shell vs Terminal vs Bash
  1. **Shell**
     > The `shell` is the program inside the terminal that reads your commands. On Ubuntu it's called Bash.  
     > A `shell` is a program that accepts commands, interprets them and coordinates their execution.
  2. **Terminal**
     > A `terminal` is an interface through which you interact with a computer using text-based input and output(commands).  
     > The `terminal` does not normally understand what ls, mkdir or pwd mean.  
     > Its primary job is to provide the interface for entering commands and displaying output.
  3. **Bash**
     > Bash stands for Bourne Again Shell. It is a particular shell program.  
     > **_`Shell`_** is the general category.  
     > **_`Bash`_** is one implementation of a shell.

## Basic Linux Commands

### Installation

```bash
wsl --version # Check whether WSL Install
wsl --list --verbose # Check installed Linux distributions
wsl --list --online # Check available Linux distributions
wsl --install --web-download -d Ubuntu-26.04 # Install Ubuntu using web download
wsl --unregister Ubuntu-26.04 # Uninstall Ubuntu

# /mnt/c/ represents Windows C: drive.
# /mnt/c/Users/MUSAB represents Windows user folder.
```

### System Information

```bash
whoami # which user am I?
hostname # what is this computer called?
date # current date and time
uptime # how long since the last restart
uname -r # the kernel version
cat /etc/os-release # which Ubuntu version
```

### Display Text

```bash
echo Hello Linux
```

### cat

cat is a Linux command that displays the contents of a file in the terminal.

```bash
cat /etc/os-release # read the file content
cat filename.txt
cat file1.txt file2.txt # read multiple files
cat -n service/app.conf # display line numbers
cat > incoming/notes.txt # create/write a file
```

### Clear Terminal

```bash
clear
```

### Understanding the prompt

```bash
hmed@lab-pc-07:~$
 | | ||
 | | |+-- $ = normal user (# would mean the root/admin user)
 | | +--- ~ = you are in your home folder
 | +--------- computer name
 +----------------- your username
```

### How a command is built

```bash
ls # command alone
ls -l # command + option (changes how it behaves)
ls -l /etc # command + option + argument (what to work on)
```

### Parts of command

![alt text](./images/image-2.png)

### **_A command changes state, prints output or both_**

- **State** is the current condition of the system. For example, the contents of a directory or the state of a process.
- **Output** is the information that is displayed on the terminal after executing a command.

```bash
ls -l # prints output
mkdir test # changes state if exist it will show error
# or
mkdir -p test # create test if exit don't show error
mkdir -p service/logs # it will create service and also in service create logs
```

### Some important directories

```bash
Directory   Purpose
/ # Root of the filesystem
/home # Users' personal directories
/root # Root user's home directory
/etc # System configuration files
/var # Logs and changing application data
/bin # Essential user commands
/tmp # Temporary files
/mnt # Mounted filesystems, including Windows drives
```

- **Applications (User Space)**  
  These are programs that you use or execute.
  - Firefox
  - Google Chrome
  - Python
  - VS Code
  - Docker CLI
  - Your Node.js application
    These programs normally run in what's called User Space.

    User Space is an execution environment where ordinary applications run with restricted privileges.

    Why restricted?

    Imagine if every application could directly control your entire RAM or modify disk hardware without restrictions.

- **The Kernel (Kernel Space)**
  This is where the Linux kernel executes.

  It manages important system resources.
  1. Process Management
  2. Memory Management
  3. Filesystem and Storage Management
  4. Networking

- **Hardware**
  This is the physical equipment:
  - CPU
  - RAM
  - SSD/HDD
  - Network card
  - USB devices
    > The kernel coordinates access to these resources.

- **System Call (syscall)**.

  A system call is a controlled mechanism through which an application requests a service from the kernel.

### Keyboard Shortcuts

| Shortcut  | Description                                    |
| --------- | ---------------------------------------------- |
| Ctrl + C  | Interrupt the current command                  |
| Ctrl + D  | End of file (EOF) or exit the shell            |
| Ctrl + Z  | Suspend the current command                    |
| Ctrl + A  | Move the cursor to the beginning of the line   |
| Ctrl + E  | Move the cursor to the end of the line         |
| Ctrl + L  | Clear the terminal screen                      |
| Ctrl + U  | Cut the line before the cursor                 |
| Ctrl + K  | Cut the line after the cursor                  |
| Ctrl + W  | Cut the word before the cursor                 |
| Ctrl + Y  | Paste the last cut text                        |
| Ctrl + R  | Search command history                         |
| Ctrl + S  | Stop output to the screen (XOFF)               |
| Ctrl + Q  | Resume output to the screen (XON)              |
| Ctrl + \  | Quit the current command                       |
| Ctrl + T  | Swap the last two characters before the cursor |
| Ctrl + \_ | Undo the last editing command                  |
| Alt + B   | Move backward one word                         |
| Alt + F   | Move forward one word                          |
| Alt + D   | Delete the word after the cursor               |
| Alt + T   | Swap                                           |

### Linux File System

![alt text](./images/image.png)

```bash
pwd # Print working directory
ls .  # List files and directories
ls -a # List all files and directories, including hidden ones
ls -l # List files and directories in long format
ls -la # List all files and directories in long format, including hidden ones
ls -lh # List files and directories in long format with human-readable sizes
ls -lS # List files and directories in long format, sorted by size
ls -lt # List files and directories in long format, sorted by modification time
ls -lR # List files and directories in long format, recursively
ls -l --sort=extension # List files and directories in long format, sorted by extension
ls -l --sort=time # List files and directories in long format, sorted by modification time
ls -l --sort=size # List files and directories in long format, sorted by size
ls -l --sort=version # List files and directories in long format, sorted by version
ls -l --sort=none # List files and directories in long format, sorted by none
ls -l --sort=extension --reverse # List files and directories in long format, sorted by extension in reverse order
```

### Moving around

```bash
cd   # Change directory to home directory
cd ~ # The tilde (~) is Bash's shorthand for home directory and take to home directory
cd $HOME # also take to home directory
cd / # take you to root directory
cd . # keeps you in current directory
cd .. # take you current directroy's parent
cd - # take back to previous directory
```

![alt text](./images/image-1.png)

### Absolute and Relative paths

- An `Absolute Path` start with `/`. It's the full address from the root and works from anywhere. Example:
  `/home/ahmed/bootcamp`
- An `Relative Path` starts from where you are now.
  > Hidden files start with a dot (for example .bashrc). ls hides them; ls -a shows them.
- imagine your current directory is:

  ```bash
  /home/musab/project
  ```

  and it contains

  ```bash
  project/
  ├── app.conf
  └── logs/
      └── app.log
  ```

  You can access these locations using relative paths:  
   `app.conf`  
   `logs/app.log`

### Memory

```bash
free -h # Check available memory
df -h # Check disk space
```

### Remove file/direcrtory

```bash
rm backup.txt # remove file
rm -r backup # remove directory and its contents(along inside it)
rmdir backup # remove empty directory
rm -rf backup # remove directory and its content forcefully
rm -i *.txt / backup.txt # ask for confirmation and remove all files with .txt extension or backup.txt file if not * use
```

### File

#### **_A regular file stores a sequence of `bytes.`_**

### What is a directory?

#### **_A directory is also called a folder._**

### printf

`printf` is a Bash builtin command used to display formatted text in the terminal.

Unlike `echo`, `printf` does not automatically add a new line at the end.

#### Example

```bash
printf 'Hello World\n'
```

```OUTPUT
Hello World
```

### Format Specifiers and Escape Sequences

| Symbol | Meaning                       |
| ------ | ----------------------------- |
| `%s`   | Print a string (text)         |
| `\n`   | New line                      |
| `%d`   | Print an integer              |
| `%f`   | Print a floating-point number |
| `\t`   | Horizontal tab                |

### Using Variables

In Bash, **_`$`_** is used to access the value stored in a variable.

```bash
printf '%s\n' "$HOME" # $HOME displays the user's home directory.
printf '%s\n' "$USER" # $USER displays the current username.
```

```OUTPU
/home/musab
musab
```

### Using Multiple Variables

```bash
printf '%s %s\n' "$USER" "$HOME"
```

### Users

1. `Normal User:`
   A normal user can:
   - Create files and folders in permitted locations.
   - Run applications and commands.
   - Install or modify things in locations where they have permission.
   - Access their own home directory.
     However, they cannot freely modify protected system files.
2. `Root User:`  
   `root` is a special administrative account in Linux.
   For example, root can:
   - Install and remove system software.
   - Modify protected system configuration files.
   - Manage other users.
   - Change file permissions and ownership.
   - Access files belonging to other users.

### What is a workspace?

A workspace is a dedicated directory where you keep the files and folders related to a particular project or task.

### tree

`tree` is a command-line utility that displays the directory structure in a tree-like format. It helps visualize the hierarchy of files and directories.

```bash
ls -R # list all files and directories recursively without tree
sudo apt update # updating apt
sudo apt install tree # installing tree
tree --version # show version of installed tree
tree "$HOME/bootcamp" # show the tree structure of bootcamp
tree ~/bootcamp/lectu3re01 # tree for lecture01
tree -L 1 ~/bootcamp # Displays one level
tree -L 2 ~/bootcamp # Displays two levels
tree -d ~/bootcamp # Displays directories only
tree -a ~/bootcamp # Displays hidden files and directories
```

## File Handling

### Create file

```bash
touch filename.type
```

### Write in file

`>` Creates or overwrites a file  
`>>` Appends to a file if it exists, or creates it if it doesn't

```bash
# using printf
printf 'port=8000\ndebug=false\n' > service/app.conf
# using cat
cat >> notes.txt # note pad will open, write and press Ctrl + D to save and exit
cat > notes.txt # create new file and press Ctrl + D to save and exit
# using echo
# echo write text or value(variable) on terminal
echo -e "Hello DevOps\n" > app.txt
cat app.text
# or
this will create and write the file
cat > incoming/app.txt
#using nano
nano notes.txt
# or
nano > incoming/notes.txt
```

> **_`echo`_** Used to display text or variables, while `-e` enables interpretation of escape sequences like `\n` and `\t`.  
> **_`printf`_** Used to display formatted text and interpret escape sequences like `\n` and `\t` by default.

1. Write in a File (Redirection)
   Redirection operators
   > Creates a file or overwrites existing content.
   >
   > > Appends content to a file, or creates it if it doesn't exist.
2. Using printf
   bash
   printf 'port=8000\ndebug=false\n' > service/app.conf

printf prints formatted text.
\n creates a new line.

> redirects output into a file. 3. Using cat
> Create or overwrite a file
> bash
> cat > notes.txt

Type your content directly into the terminal.
Press Ctrl + D to finish.
Append content to a file
bash
cat >> notes.txt

Adds new content at the end of the file.
Press Ctrl + D to finish.
Read a file
bash
cat notes.txt

Displays the contents of a file in the terminal.

Remember: cat without redirection reads and displays file contents.

4. Using echo
   Display text in terminal
   bash
   echo "Hello DevOps"

Write text into a file
bash
echo "Hello DevOps" > app.txt

Use escape sequences
bash
echo -e "Hello DevOps\nWelcome to Linux" > app.txt

echo displays text or variable values.
-e enables interpretation of escape sequences.
\n means new line.
\t means tab. 5. Using nano
Open or create a file
bash
nano notes.txt

Create or edit a file inside another directory
bash
nano incoming/notes.txt

Nano is a command-line text editor.

Important Nano shortcuts
Shortcut Purpose
Ctrl + O Save file
Ctrl + X Exit Nano
Ctrl + K Cut a line
Ctrl + U Paste a cut line
Ctrl + W Search text
Ctrl + G Open help 6. Important Linux File Commands
Command Purpose
touch app.txt Create an empty file
mkdir config Create a directory
ls List files and directories
ls -l Show detailed file information
cat app.txt Read file contents
nano app.txt Create or edit a file
pwd Show current directory
cd Change directory 7. Quick Comparison
Command Action
cat file.txt Read file
cat > file.txt Create/overwrite file
cat >> file.txt Append to file
nano file.txt Create/edit file
echo "Hello" Display text
printf "Hello\n" Print formatted text 8. DevOps Practice

Try these commands yourself:

bash

# Create a directory

mkdir config

# Create a configuration file

printf 'port=8000\ndebug=false\n' > config/app.conf

# Read the file

cat config/app.conf

# Append another setting

echo 'environment=development' >> config/app.conf

# Read updated content

cat config/app.conf

# Edit the file

nano config/app.conf

# List files

ls -l config

Linux learning tip: Practice these commands regularly. Understanding file creation, reading, writing, and appending is essential for working with Linux configuration files and DevOps tasks.

### Read a file

```bash
cat service/app.conf # Display the entire file
less service/app.conf # Read a file page by page
```

### Find File Extention/Type of File

```bash
file service/app
```
