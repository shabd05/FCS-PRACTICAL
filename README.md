Fundamentals of Computer Science -- Practical File
Course Code: 26CSE0107
Programme: Bachelor of Engineering -- Computer Science & Engineering
Institution: Chitkara University, Punjab
Student: Shabd Setia
Roll Number: 2610990379
Semester / Batch: 1st Semester, 2026
Faculty: Dr. Sunil Gupta

About
This repository documents the practical work covered in the Fundamentals of Computer Science practical file. It focuses on Linux fundamentals, C compilation, process and memory management, version control, cloud computing, virtualization, and system performance monitoring.

The practical file contains 13 experiments. The topics below follow the experiment index in the submitted document.

Practical Experiments
                       No. Experiment / Topic    Coverage
                         1 Linux installation,   Installing and
                           GCC and Makefile      configuring Linux in
                                                 Oracle VirtualBox;
                                                 GCC basics, compiling
                                                 and running C
                                                 programs, file
                                                 timestamps, and
                                                 automating builds
                                                 with `make`.

                         2 Basic Linux commands  Navigation with `ls`
                                                 and `cd`; file
                                                 operations with `cp`,
                                                 `mv`, and `rm`;
                                                 viewing files with
                                                 `cat` and `less`;
                                                 locating commands and
                                                 descriptions with
                                                 `whereis` and
                                                 `whatis`.

                         3 Directory-oriented    Working with
                           commands              directories using
                                                 `cd`, `pwd`, `mkdir`,
                                                 and `rmdir`.

                         4 Basic and user-status User privileges, help
                           commands              and history,
                                                 user/session
                                                 identity, system
                                                 information, resource
                                                 status, date/time,
                                                 hostname, terminal
                                                 clearing, and reboot
                                                 commands.

                         5 Process creation and  Linux process
                           management            creation and
                                                 lifecycle using
                                                 `fork()`, `exec()`,
                                                 and `wait()`,
                                                 including
                                                 parent--child
                                                 relationships.

                         6 Linux memory          Memory inspection
                           management            with `free` and
                                                 `vmstat`; memory
                                                 allocation concepts
                                                 and calls including
                                                 `malloc()` and
                                                 `sbrk()`.

                         7 Version control with  Creating
                           Git                   repositories, staging
                                                 changes, committing
                                                 work, and viewing
                                                 commit history.

                         8 Linux command-line    File and directory
                           operations            management,
                                                 navigation, viewing
                                                 file contents, and
                                                 command-line help.

                         9 GitHub repository     Creating and
                           workflow              synchronizing local
                                                 and remote
                                                 repositories using
                                                 Git commands.

                        10 Cloud computing       Understanding
                           service models        Infrastructure as a
                                                 Service (IaaS),
                                                 Platform as a Service
                                                 (PaaS), and Software
                                                 as a Service (SaaS).

                        11 Cloud-based virtual   Creating an Ubuntu
                           machine               virtual machine on
                                                 Google Cloud Compute
                                                 Engine and performing
                                                 basic Linux
                                                 operations.

                        12 Virtualization        Creating and using an
                                                 Ubuntu virtual
                                                 machine with Oracle
                                                 VirtualBox.

                        13 System performance    Monitoring CPU,
                           monitoring            memory, disk
                                                 activity, and
                                                 processes using
                                                 `top`, `htop`,
                                                 `vmstat`, `iostat`,
                                                 and `free`.
Tools and Technologies
Operating systems: Linux / Ubuntu
Virtualization: Oracle VM VirtualBox
Compiler and build tools: GCC, GNU Make
Programming language: C
Command-line environment: Bash / Linux terminal
Version control: Git and GitHub
Cloud platform: Google Cloud Compute Engine
System monitoring: top, htop, vmstat, iostat, free
Getting Started
The practicals are primarily designed for a Linux environment. You can use a native Linux installation or an Ubuntu virtual machine.

1. Prepare an Ubuntu environment
Install Oracle VirtualBox and obtain an Ubuntu ISO from the official Ubuntu website. Create a virtual machine, allocate suitable memory and storage, attach the ISO, and complete the Ubuntu installation.

Oracle VirtualBox
Ubuntu
2. Install development tools
On Ubuntu, update package information and install the GCC build tools:

sudo apt update
sudo apt install build-essential
Verify GCC and Make:

gcc --version
make --version
3. Try compiling a C program
Create a file named hello.c:

#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
Compile and execute it:

gcc -Wall hello.c -o hello
./hello
Learning Outcomes
After completing the practical work, students gain introductory hands-on experience with:

Installing and configuring a Linux environment.
Navigating the Linux filesystem and managing files and directories.
Using terminal help, user-status, and system-information commands.
Compiling, linking, and executing C programs with GCC.
Automating multi-file builds using Makefiles.
Creating and synchronizing Git and GitHub repositories.
Understanding Linux process creation and memory allocation.
Explaining cloud service models and working with cloud-hosted virtual machines.
Creating local virtual machines and monitoring system resources.
Suggested Repository Structure
A possible way to organize the practical work is:

.
├── README.md
├── experiment-01-linux-gcc-make/
├── experiment-02-basic-linux-commands/
├── experiment-03-directory-commands/
├── experiment-04-user-and-system-commands/
├── experiment-05-process-management/
├── experiment-06-memory-management/
├── experiment-07-git-basics/
├── experiment-08-linux-cli-operations/
├── experiment-09-github-workflow/
├── experiment-10-cloud-service-models/
├── experiment-11-google-cloud-vm/
├── experiment-12-virtualbox-virtualization/
└── experiment-13-system-monitoring/
This is a suggested structure; adjust it to match the files actually included in your repository.

Notes
Commands and procedures may vary slightly across Linux distributions and software versions.
Review commands carefully before running operations that delete or modify files.
Cloud-platform activities may require an appropriately configured account and may incur charges. Check the platform's pricing and shut down resources when they are no longer needed.
This README summarizes the practical-file topics; it does not imply that every experiment's source files or scripts are included in this repository.
Course: Fundamentals of Computer Science (26CSE0107)
Submitted by: Shabd Setia · Roll No.: 2610990370

