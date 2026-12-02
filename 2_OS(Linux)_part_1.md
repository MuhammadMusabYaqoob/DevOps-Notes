# Operating System (OS)

## What is an Operating System?

An Operating System (OS) is system software that manages computer hardware and software resources and provides an environment in which applications can run.

In simple words, an operating system acts as a bridge between applications and computer hardware.

  * CPU – processes instructions.
  * RAM – temporarily stores data.
  * Hard disk/SSD – stores files.
  * Keyboard and mouse – allow you to interact with the computer.

But how do all these components work together?  
That's the job of an `operating system`.

## Responsibilities of an Operating System

### 1. Process Management

A process is a program that is currently running.

The OS manages running processes and allocates CPU time to them.

Examples:
- Google Chrome
- VS Code
- Node.js application

### 2. Memory Management

The OS manages RAM (Random Access Memory).

It manages how memory is allocated and used by running applications.

### 3. File System Management

The OS manages how files and directories are stored and accessed.

Examples:
- Creating files.
- Reading files.
- Modifying files.
- Deleting files.
- Managing file permissions.

### 4. Device Management

The OS manages communication with hardware devices.

Examples:
- Keyboard
- Mouse
- Printer
- Monitor
- USB devices

It commonly uses device drivers to communicate with hardware.

### 5. Security and User Management

The OS manages users and their permissions.

For example:
- A normal user may not be allowed to modify protected system files.
- An administrator has additional privileges.

### 6. Networking

The OS manages network communication.

Examples:
- Connecting to Wi-Fi.
- Communicating with other computers.
- Managing network interfaces.
- Sending and receiving network data.

## Examples of Operating Systems

- Windows
- macOS
- Linux-based operating systems
- Android

## Basic Architecture

User → Applications → Operating System → Hardware

The operating system manages access to hardware resources and provides services to applications.

## Process Management

### 1. What is a Program?

A program is a set of instructions written to perform a particular task.

Examples:
- Google Chrome
- VS Code
- Calculator
- Node.js application

A program is stored on a storage device such as an SSD or HDD.

### 2. What is a Process?

A process is a program that is currently executing.

When a program is launched, the operating system loads the necessary code and resources into memory and creates a process.

A process has:
- Process ID (PID).
- Memory address space.
- Open files.
- Security credentials.
- One or more threads.

### 3. What is a Thread?

A thread is the smallest unit of execution that the operating system schedules within a process.

A process can contain one or multiple threads.

Threads within the same process share resources such as:
- Process memory (address space).
- Open files.
- Other process resources.

Each thread has its own execution state, including its own stack and CPU registers.

### 4. Process vs Thread

| Process | Thread |
|---|---|
| A program in execution. | A unit of execution within a process. |
| Has its own address space. | Shares process address space. |
| Has its own process resources. | Shares many resources with other threads. |
| More expensive to create. | Generally cheaper to create. |
| Processes are isolated from each other. | Threads can communicate through shared memory. |

### 5. What is Multitasking?

Multitasking means an operating system manages multiple running processes so they can make progress seemingly at the same time.

For example:
- Listening to music.
- Browsing the internet.
- Writing code in VS Code.
- Downloading a file.

The operating system manages CPU time between processes.

### 6. What is Multithreading?

Multithreading means executing multiple threads within a single process.

For example, a video application might have different threads for:
- Playing video.
- Processing audio.
- Handling user interactions.
- Downloading data.

### Multitasking vs Multithreading

| Multitasking | Multithreading |
|---|---|
| Multiple processes make progress. | Multiple threads make progress. |
| Can involve different applications. | Threads belong to a process. |
| Processes have separate address spaces. | Threads share their process's address space. |

### 7. What is CPU Scheduling?

CPU scheduling is the process by which the operating system decides which ready process or thread gets CPU time.

The CPU scheduler selects a task from the ready queue for execution.

### 8. What are Parent and Child Processes?

A process can create another process.

- Parent Process: The process that creates another process.
- Child Process: The newly created process.

For example, a shell can create a child process to execute a Python script.

In Linux:
- PID = Process ID.
- PPID = Parent Process ID.

### 9. What are Foreground and Background Processes?

**Foreground Process:**

A foreground process runs interactively in your terminal and occupies the shell until it finishes or is suspended.

**Background Process:**

A background process can run without keeping your terminal occupied.

Examples:

```bash
# Run in foreground
python3 app.py

# Run in background
python3 app.py &
```

The `&` tells the shell to start the command as a background job.

> Modern browsers like **Chrome** often use multiple processes, not just one process with multiple threads.

# Introduction to Linux

## 1. What is Linux?

Linux is an open-source operating-system family used on computers, servers, cloud platforms, embedded devices, and many other systems.

Technically, Linux is the name of the kernel. Linux distributions combine the Linux kernel with other software to provide a complete operating system.

### Examples
- Ubuntu
- Debian
- Fedora
- Kali Linux
- Red Hat Enterprise Linux (RHEL)

## 2. Why was Linux created?

- Linux was created by Linus Torvalds in 1991.
- The original goal was to develop a free, Unix-like operating-system kernel.
  > Unix is an operating-system family that started in 1969 at Bell Labs. It introduced many important ideas that influenced modern operating systems, including Linux.  
  Unix was designed to help people use computers efficiently.  
  **On of those feature is:** Command-line interface. Users can control the system by typing commands.  

  **So remember**
    * Unix = Original operating-system family.
    * Unix-like = Similar design and behavior to Unix.
    * Linux = A Unix-like operating-system kernel.
- Developers around the world contributed to it.
- Linux became widely used because it is open-source, flexible, customizable, stable, and reliable.

## 3. Where is Linux used?

- Desktop Computers
- Servers
- Cloud Computing
- Mobile Devices (Android)
- Embedded Systems

## 4. What is a Linux Distribution (Distro)?

A Linux distribution is a complete operating system that includes:

- Linux kernel
- System utilities and tools
- Package manager
- Applications and other software
- Sometimes a graphical desktop environment

## 5. Popular Linux Distributions

- **Ubuntu:** Beginner-friendly distribution, commonly used for development, servers, and cloud environments.
- **Debian:** Known for stability and widely used as a base for other distributions.
- **Fedora:** Often includes newer technologies and software.
- **Kali Linux:** Designed for penetration testing and security assessments.
- **Red Hat Enterprise Linux (RHEL):** Enterprise-focused distribution used in business environments.

## 6. My Linux Setup

- **Ubuntu:** Linux distribution.
- **24.04:** Ubuntu version.
- **LTS:** Long Term Support.
- **WSL2:** Windows Subsystem for Linux 2. It allows running a Linux environment inside Windows using a lightweight virtualized Linux environment.

# Linux Kernel

## 1. What is a Kernel?

what we learned:  

An Operating System (OS) manages computer hardware and software resources and provides an environment for applications.

The kernel is the core component of an operating system. It manages communication between software and hardware.

It works as a bridge between software and computer hardware.

When you open Chrome:
1. You click the Chrome icon.
2. The operating system starts the Chrome process.
3. The kernel manages the CPU and memory resources Chrome needs.
4. The CPU executes Chrome's instructions.
5. Chrome appears on your screen.  

The kernel helps make this interaction possible.

## 2. Main Responsibilities of the Kernel

The kernel performs several important jobs.

### A. Process Management
The kernel manages processes running on computer.

For example, imagine you have these applications open:
- Chrome
- VS Code
- Spotify

Each application runs one or more processes.

The kernel helps:

- Creates and terminates processes.
- Schedules processes to use the CPU.
- Pauses and resumes processes.

### B. Memory Management

The kernel manages the computer's RAM.

For example:

Suppose computer has 8 GB of RAM.
- Chrome needs memory.
- VS Code needs memory.
- Ubuntu needs memory.
- Other applications need memory.

The kernel:

- Manages computer RAM.
- Allocates memory to processes.
- Keeps processes' memory spaces isolated.

### C. Device Management
- Manages communication with hardware devices.
- Uses device drivers to communicate with hardware.

Examples:
- Keyboard
- Mouse
- Hard drive
- USB devices
- Network card

**Device Driver:** Software that allows the operating system's kernel to communicate with a particular hardware device.

### D. File System Management
- Provides mechanisms used to access files and directories.
- Wen open a file, the kernel helps retrieve its data from the storage device.

### E. Networking
- Provides networking functionality.
- Helps handle network communication.

## 3. What is a System Call?

This is an important concept.

Applications cannot directly control hardware or access all kernel resources whenever they want.

Instead, applications request services from the kernel through something called a system call.

A system call is a controlled way for a program to request a service from the operating system kernel.

Examples:
- Open a file.
- Read data from a file.
- Create a process.
- Allocate memory.
- Send data over a network.

## How an Application Accesses a File

A simplified example of how an application communicates with the operating system to access a file.

```mermaid
flowchart TD
    A["Application<br/>Requests to open a file"]
    B["System Call<br/>open()"]
    C["Kernel<br/>Handles the file access request"]
    D["Storage Device<br/>Provides the file data"]

    A --> B
    B --> C
    C --> D

    style A fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    style B fill:#2563eb,color:#ffffff,stroke:#93c5fd
    style C fill:#064e3b,color:#ffffff,stroke:#34d399
    style D fill:#374151,color:#ffffff,stroke:#9ca3af
```

### Understanding the Workflow

1. **Application:** An application requests to open a file.
2. **System Call:** The application uses a system call to request file access from the operating system.
3. **Kernel:** The kernel handles the request and manages access to the file.
4. **Storage Device:** The storage device provides the requested file data.

**Important concepts:**

- **System Call:** A way for an application to request a service from the operating system's kernel.
- **Kernel:** The core part of an operating system that manages hardware and system resources.
- **Storage Device:** Hardware such as an HDD or SSD that stores files and data.

## 4. User Mode vs Kernel Mode

CPU supports different execution modes. Two important ones are:

| User Mode | Kernel Mode |
|---|---|
| Applications generally run here. | Kernel code runs here. |
| Restricted access to hardware and privileged operations. | Can perform privileged operations. |
| Requests kernel services through system calls. | Handles those requests. |

# Linux Architecture

## 1. What is Linux Architecture?

Linux architecture describes how the different components of a Linux operating system are organized and how they communicate with each other.

A simplified Linux architecture has four main layers:

1. Hardware
2. Kernel
3. System Libraries and System Utilities
4. User Applications and Shell
d ---> c
c -- b 
b -- a
```mermaid
flowchart TD
    A["User Applications<br/>Chrome, VS Code, Python"]
    B["Shell<br/>Bash, Zsh"]
    C["System Libraries and Utilities<br/>glibc, ls, cp, mv"]
    D["Kernel<br/>Process, Memory, Device Management"]
    E["Hardware<br/>CPU, RAM, Disk, Keyboard, Network Card"]

    E --> D
    D --> C
    C --> B
    B --> A

    style A fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
    style B fill:#581c87,color:#ffffff,stroke:#c084fc
    style C fill:#064e3b,color:#ffffff,stroke:#34d399
    style D fill:#92400e,color:#ffffff,stroke:#fbbf24
    style E fill:#374151,color:#ffffff,stroke:#9ca3af
```

## 2. Four Main Layers of Linux Architecture

### A. Hardware

Hardware means the physical components of a computer.

Examples:
- CPU
- RAM
- Hard disk or SSD
- Keyboard
- Mouse
- Network card

The kernel manages access to these resources.

### B. Kernel

We already studied the kernel in our previous lesson.

The kernel is the core of Linux. Its responsibilities include:

- Process management
- Memory management
- Device management
- File system management
- Networking

It manages access to hardware resources.

It acts as the bridge between software and hardware.

### C. System Libraries

Now, let's understand something new.

A system library is a collection of pre-written code that applications can use to perform common operations or access operating-system services.

For example, an application may need to open a file.

Instead of directly implementing all the low-level details, it can use a library function.

Example:
- glibc (GNU C Library)

A simplified flow:


### How an Application Communicates with the Kernel

```mermaid
flowchart LR
    A["Application"] --> B["Library Function"] --> C["System Call"] --> D["Kernel"]

    style A fill:#1e3a8a,color:#ffffff
    style B fill:#581c87,color:#ffffff
    style C fill:#2563eb,color:#ffffff
    style D fill:#064e3b,color:#ffffff
```

### Understanding Each Step

1. **Application:** A program requests an operating system service, such as opening a file.
2. **Library Function:** Provides a convenient function that an application can call to request the service.
3. **System Call:** Transfers the request from user space to kernel space.
4. **Kernel:** Handles the request and manages the required system resources.

**Example:**

When a Python application needs to open a file:

- Python calls a file-handling function.
- The underlying library/runtime uses operating system interfaces.
- A system call requests file access from the kernel.
- The kernel handles the request and returns the result.

**Remember:** Applications normally run in user space, while the kernel operates in kernel space. System calls provide a controlled way to request kernel services.

**Remember:** libraries don't replace the kernel. They provide convenient interfaces for applications.

### D. Shell and System Utilities

The shell is a program that allows users to interact with the operating system through commands.

For example, when you type:
- Bash
- ls
- cd
- mkdir
- touch
- cp
- mv
- rm

The shell is not the kernel. They are two different things.

The shell interprets your command and starts the appropriate program.

### Shell vs Terminal vs Bash vs CMD vs PowerShell

#### 1. Shell

The **shell** is the program inside the terminal that reads your commands. On Ubuntu it's called Bash.  
A **shell** is a program that accepts commands, interprets them and coordinates their execution.

It acts as an interface between the user and the operating system.

Different operating systems have different shells, such as `Bash`, `CMD` and `PowerShell`.

#### 2. Terminal

A **terminal** is an interface through which you interact with a computer using text-based input and output (commands).  
The **terminal** does not normally understand what `ls`, `mkdir` or `pwd` mean.  
Its primary job is to provide the **interface** for entering commands and displaying output.

**Examples:**
- Ubuntu Terminal (Linux)
- Windows Terminal (Windows)

#### 3. Bash

Bash stands for **Bourne Again Shell**.

It is a particular shell program commonly used in Linux.

Bash reads and interprets commands and executes programs.

**Examples of Bash commands:**

```bash
ls
pwd
mkdir Projects
cd Documents
```

- **Shell** is the general category.
- **Bash** is one implementation of a shell.

#### 4. CMD (Command Prompt)

CMD stands for **Command Prompt**.

It is a command-line `interpreter` provided by Windows.

Like Bash, CMD accepts commands, interprets them, and executes programs.

**Examples:**

```cmd
dir
cd Documents
mkdir Projects
cls
```

CMD is a shell, not a terminal application.

#### 5. PowerShell

PowerShell is an advanced command-line shell and scripting language developed by Microsoft.

It is used for executing commands, automating tasks, and managing operating systems.

Unlike CMD and Bash, PowerShell works extensively with structured objects rather than just plain text.

**Examples:**

```powershell
Get-ChildItem
Get-Location
New-Item -ItemType Directory Projects
Clear-Host
```

PowerShell is available on Windows, Linux, and macOS.

### 6. Linux and Ubuntu

**Linux** is an operating-system kernel. Linux-based operating systems combine the Linux kernel with system utilities, libraries, and applications.

**Ubuntu** is a Linux distribution built around the Linux kernel.

> Note: We will discuss Linux ***distributions*** in detail in a later section.

Ubuntu provides a graphical terminal application called **Terminal**, in which you commonly use the **Bash shell**.

**Example:**

- Operating System: Ubuntu
- Terminal: Ubuntu Terminal
- Shell: Bash
- Command: `ls`

### 7. Quick Comparison

| Term | What it is | Commonly used in |
|---|---|---|
| Shell | Command interpreter | Linux, Windows, macOS |
| Terminal | Text-based interface application | Linux, Windows, macOS |
| Bash | A particular shell | Linux, macOS |
| CMD | Windows command interpreter | Windows |
| PowerShell | Shell and scripting language | Windows, Linux, macOS |
| Linux | Operating-system kernel | Linux-based systems |
| Ubuntu | Linux distribution | Linux |

### 8. Important Concepts to Remember

- **Terminal** = Where you type commands and see results.
- **Shell** = The program that interprets your commands.
- **Bash** = A specific shell commonly used in Linux.
- **CMD** = A Windows command interpreter.
- **PowerShell** = An advanced shell and scripting language.
- **Linux** = An operating-system kernel.
- **Ubuntu** = A Linux distribution.

### 9. How They Work Together

#### Example: Using Ubuntu

```mermaid
flowchart TD
    A["User"]
    B["Ubuntu Terminal<br/>(Interface)"]
    C["Bash<br/>(Shell)"]
    D["Linux Kernel"]
    E["Hardware"]

    A --> B --> C --> D --> E

    style A fill:#1e3a8a,color:#ffffff
    style B fill:#0891b2,color:#ffffff
    style C fill:#d97706,color:#ffffff
    style D fill:#2563eb,color:#ffffff
    style E fill:#374151,color:#ffffff
```
---

#### Example: Using Windows


```mermaid
flowchart TD
    A["User"]
    B["Windows Terminal<br/>(Interface)"]
    C["PowerShell or CMD<br/>(Shell)"]
    D["Windows Operating System"]
    E["Hardware"]

    A --> B --> C --> D --> E

    style A fill:#1e3a8a,color:#ffffff
    style B fill:#0891b2,color:#ffffff
    style C fill:#d97706,color:#ffffff
    style D fill:#2563eb,color:#ffffff
    style E fill:#374151,color:#ffffff
```

## 10. Remember

A **terminal** is where you interact with a shell.

A **shell** interprets your commands.

**Bash, CMD, and PowerShell** are different command interpreters.

### How User Interacts with Linux

```mermaid
flowchart TD
    A["USER<br/>Person interacting with the system"]
    B["TERMINAL<br/>Interface for entering commands"]
    C["SHELL<br/>Interprets and executes commands"]
    D["KERNEL<br/>Manages system resources and hardware"]
    E["HARDWARE<br/>CPU, RAM, Disk, Keyboard"]

    A --> B
    B --> C
    C --> D
    D --> E

    OS["OPERATING SYSTEM"]
    OS -.-> C
    OS -.-> D

    style A fill:#111827,color:#ffffff,stroke:#9ca3af
    style B fill:#0891b2,color:#ffffff,stroke:#67e8f9
    style C fill:#d97706,color:#ffffff,stroke:#fbbf24
    style D fill:#2563eb,color:#ffffff,stroke:#93c5fd
    style E fill:#111827,color:#ffffff,stroke:#9ca3af
    style OS fill:#1e3a8a,color:#ffffff,stroke:#60a5fa
```

### Understanding Each Component

1. **User:** The person who interacts with the computer.
2. **Terminal:** Provides an interface where users enter commands.
3. **Shell:** Reads and interprets commands, then executes them. Examples include Bash and Zsh.
4. **Kernel:** The core of the operating system. It manages CPU, RAM, processes, storage, and hardware devices.
5. **Hardware:** Physical components such as CPU, RAM, SSD, keyboard, and network card.

### How They Work Together

Imagine you execute this command:

```bash
ls
```

- **User:** Enters the `ls` command.
- **Terminal:** Accepts the command.
- **Shell:** Interprets the command and runs the `ls` program.
- **Kernel:** Provides the required services, such as accessing directory information.
- **Hardware:** The storage device provides the necessary data when needed.
- **Result:** The terminal displays the directory contents.

### Important Concepts

- Terminal and shell are not the same thing.
- Terminal is the interface; shell is the command interpreter.
- Shell interacts with the kernel through operating system interfaces.
- Kernel manages access to hardware resources.
- Shell and kernel are important components of the operating system environment.


### The Layers of a Linux System

```mermaid
flowchart BT
    U["USERS"]

    P["Standard Utility Programs<br/>Shell, Editors, Compilers, etc."]

    L["Standard Library<br/>open(), close(), read(), write(), fork(), etc."]

    K["LINUX OPERATING SYSTEM (KERNEL)<br/>Process Management<br/>Memory Management<br/>File System<br/>Input / Output (I/O)"]

    H["HARDWARE<br/>CPU, Memory, Disks, Terminals, etc."]

    U -->|"User Interface"| P
    P -->|"Library Interface"| L
    L -->|"System Call Interface"| K
    K --> H

    subgraph UM["USER MODE"]
        direction BT
        U
        P
        L
    end

    subgraph KM["KERNEL MODE"]
        direction BT
        K
    end

    style U fill:#111827,color:#ffffff,stroke:#9ca3af
    style P fill:#7e22ce,color:#ffffff,stroke:#c084fc
    style L fill:#2563eb,color:#ffffff,stroke:#93c5fd
    style K fill:#065f46,color:#ffffff,stroke:#34d399
    style H fill:#374151,color:#ffffff,stroke:#9ca3af

    style UM fill:#1e1b4b,color:#ffffff,stroke:#818cf8
    style KM fill:#064e3b,color:#ffffff,stroke:#34d399
```

# Linux File System Hierarchy

## 1. What is a File System?

A file system is the way an operating system organizes, stores, and manages files and directories on a storage device.

For example, in Windows, you might see:

```text
C:\
├── Users
├── Program Files
├── Windows
└── Documents
```

> Linux organizes its files differently. It uses a single directory structure that starts from **`/`**.


## 2. What is the Root Directory `/`?

In Linux, `/` is the starting point of the entire file system hierarchy.

It is called the root directory.

![alt text](./images/image-4.png)

**Important:**
- `/` = Root directory (the beginning of the filesystem).
- `/root` = Home directory of the root user (administrator).

```text
/
├── bin
├── boot
├── dev
├── etc
├── home
├── root
├── tmp
├── usr
└── var
```

> All these directories exist under **`/`**.

## 3. Important Linux Directories

### A. `/home`

Stores the personal directories of normal users.

Example:

```text
/home
├── noman
├── ahmed
└── ali
```

if linux username is ali, home directory will be:

```bash
/home/musab
```

You can access your home directory using:
```bash
cd ~
```

> Here, **`~`** represents the current user's home directory.

### B. `/root`

This is the home directory of the root user (administrator).

```text
/
├── home
│   └── ali
└── root
```

**imortant:** `/root` is not the same as `/`.

### C. `/etc` Et Cetera. 

Contains system-wide configuration files and settings used by the operating system and applications.

Examples:
- `/etc/passwd` – User account information.
- `/etc/hostname` – System hostname.
- `/etc/hosts` – Local hostname-to-IP mappings.
- `/etc/fstab` – Filesystem mount configuration.

### D. `/bin` Binaries

Contains essential executable programs (commands) required by users and the system, such as:
- `ls`
- `cp`
- `mv`
- `cat`

On modern Ubuntu, `/bin` is commonly a symbolic link to `/usr/bin`.

### E. `/usr` Unix System Resources

Contains user-space programs, libraries, and shared data used by the operating system and applications.

Examples:
- `/usr/bin` – User commands and executable programs.
- `/usr/lib` – Libraries used by programs.
- `/usr/share` – Shared data, documentation, and other architecture-independent files.

**Remember:** `/usr` is different from `/home`. `/home` stores users' personal files, while `/usr` stores programs, libraries, and shared resources.

### F. `/var` Variable

Contains files that frequently change during system operation, such as logs, caches, temporary files, and application data.

Examples:
- `/var/log –` System and application log files.
- `/var/cache` – Cached data.
- `/var/spool` – Queued data, such as print jobs and mail.
- `/var/tmp –` - Temporary files that may remain between reboots.
- `/var/lib –` - Variable state data used by applications and services.

### G. `/tmp` Temporary

Stores temporary files created by applications and users while the system is running
- Temporary files created by applications.
- Temporary files used during software installation.
- Short-lived files created by running programs.

**Remember:** `/tmp` is mainly for temporary files, while `/var` stores frequently changing data, such as logs, caches, and application data. and the system need to maintain.

### H. `/dev` Devices

Contains special device files that represent hardware and virtual devices, allowing the operating system and applications to interact with them.

Examples:
- `/dev/null` – Discards anything written to it.
- `/dev/sda` – Represents a disk device.
- `/dev/tty` – Represents the controlling terminal.

**Remember:** In Linux, devices are represented as files inside `/dev`.

### I. `/boot` Boot

Contains essential files required to start the Linux operating system, including the Linux kernel, initial RAM filesystem, and bootloader-related files.

**Remember:** `/boot` helps the computer load the Linux kernel and start the operating system.

- `vmlinuz` – The Linux kernel image.
- `initrd.img` – Initial RAM filesystem image used during system startup.
- `grub/` – Contains GRUB bootloader configuration and related files.

## 4. Summary Table

| Directory | Purpose |
|---|---|
| `/` | Starting point of filesystem |
| `/home` | Normal users' home directories |
| `/root` | Root user's home directory |
| `/etc` | System configuration files |
| `/bin` | Essential commands (often linked to `/usr/bin`) |
| `/usr` | Programs, libraries, shared resources |
| `/var` | Variable data, logs, caches |
| `/tmp` | Temporary files |
| `/dev` | Device files |
| `/boot` | Boot-related files |

**Next Topic:** [Linux](https://github.com/MuhammadMusabYaqoob/DevOps-Notes/blob/main/3_Linux_part_2.md)
