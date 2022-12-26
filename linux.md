What is Linux
- Operating systems that are built around the open-source Linux kernel

The Linux kernel
- Core of Linux distributor
- Open source, with many distributor
- Released by Linux Torvalds in 1991
- Permissive licensing enables broad use
- Software that communicates with computer hardware
- Can run on its own, but isn't very useful that way
- Required to run software on a computer
- Can run on a wide range of hardware
- Can be built to include support for varied hardware or specific hardware
- Not interacted with directly by most users
- Can be edited to make changes
- Source code available at Kernel.org

A Linux System
- Require a Linux kernel
- Use additional software to control the system boot process and manage running program
- Offers a large amount of customization for those who are interesting in exploring it

2 ways to interacting with Linux System
1. Graphical Desktop Environment
2. Text-based shell

Linux Desktop Environment
- Can install and switch between various desktop environment
- Many people make a choice about which desktop they use
- Popular Desktop environment include GNOME shell, KDE Plasma Desktop, LXQt, Cinnamon, MATE, and Xfce

Linux Shell
- Shell is software we use to type commands and view returned text
- Popular shells include Bash, Zsh, csh, fish, and ksh
- Being familiar with bash is a good start
- A shell can run inside of a terminal emulator in a GUI or in text mode as a console
- Can be used locally or remotely
- Software like Secure Shell (SSH) enables remote connection to a text-based console or terminal

Using the Shell
- What you need to do will determine how much you need to use the shell
- Many people use both the shell and a desktop environment to get work done
- If you plan to use the shell, decide whether you want to connect via the network or use the console directly

Software on Linux

GNU coreutils: Example are cp, mv, chmod

BusyBox
- Some system use BusyBox instead of GNU coreutils
- BusyBox often found in embedded or lightweight system
- It offers similar commands to GNU coreutils, and others

The Linux File System
- Files and directories make up the file system
- The File System Hierarchy Standard (FHS) described how the file system is organized
- Helps to ensure consistent locations across distributions 
- The top level of the file system is called the root and is represented by /(slash)
- There's only one file system root on a system
  * Everything else is attached, or mounted, within the file system
  * External drives mount in /mnt or /media
- "File System" has two meaning

User account on Linux
* Standard users
  - Human users and program or services can have their own account
  - Can't access the file that belong to other users unless specifically granted permission to do so

* Superuser (root) 
  - Can access any file on the system (and make system-wide changes)
  - Standard users can use root's privileges if they're empowered to do so with su or sudo
  - Its common to borrow the superuser privileges to perform maintenance or install software
  - It's not recommended to use the computer for normal tasks as root

* Single-user mode
  - It is available on most Linux distributions for troubleshooting porpuses
  - The singe user in single-user mode is root
  - Some embedded systems and containers use single-user mode

File Permissions
- Permissions represent what rights a user has to a given file
- They can be numeric (755) or symbolic (rwxr- xr-x)
             User------|||----------------|    |  |
             Group ---- ||---------------------|  |
             Others -----|------------------------|
- The chmod, chown, and chgrp commands are used to work with permissions

Choosing a Linux Distribution
What makes a distro?
- Preinstalled tools 3
- Decisions about how the system will be configured and how it operates
- What software is available through repositories
- How and how long distro is supported
- Which variation of the Linux kernel is used
- Core utilities
  * GNU coreutils, BusyBox, or other toolkits
- Purpose-specific tools
  * servers, utilities, configuration, desktop
- Network Configuration\
  * Netplan, NetworkManager, or others
- Package manager
  * APT, dnf, apk, zypper, or others
- System manager
  * systemd, or SysVinit
- Privilege management
  * Debian doesn't include sudo; other distros do




