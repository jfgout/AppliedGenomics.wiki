
# Applied Genomics - Lab 01 - Connecting to the supercomputer


# 1. Prerequisites:

# 1.1: VPN (Virtual Private Network)

To connect to the supercomputer, you need to be looged into the Mississippi State network. Unless you are 
connected using an ethernet cable on the campus, you will need first to log into the msstate virtual private 
network (vpn).
This requires the installation of a piece of software on your computer. Instruction on how to do this are 
available here:

For MacOS: https://servicedesk.msstate.edu/TDClient/KB/ArticleDet?ID=1547

For Windows: https://servicedesk.msstate.edu/TDClient/KB/ArticleDet?ID=1546

Follow the instructions on the msstate service desk to (links provided above) to install Cisco AnyConnect VPN 
and log into the msstate VPN.


# 1.2: SSH Client

Connection to the supercomputer is done using SSH (Secure Shell). A shell is a user interface which can 
be used to send command to a computer. In this first lab, you will learn the basic usage of a shell.


# 1.2.a) MacOS Users.

MacOS already contains all the tools needed. Launch the "Terminal" app and type: ssh [login]@lugh.biology.msstate.edu
where [login] is to be substituted by your actual login name.

If you have difficulties locating the Terminal app, you can find some help here: https://macpaw.com/how-to/use-terminal-on-mac

# 1.2.b) Windows computers:

By default, Windows does not ship with an ssh/terminal app (although that might not be true of the very latest versions).
Windows users should install the following software: MobaXterm (available for free here: https://mobaxterm.mobatek.net/)

After installing and launching MobaXterm, you can connect to the server with the following command line: ssh [login]@lugh.biology.msstate.edu
where [login] is to be substituted by your actual login name.


Note that MobaXterm is not the only software available for this task. Putty and even the recent versions of Google Chrome can also be used. However, MobaXterm is the one that I would recommend.

#------

IMPORTANT: when prompted for the password, it will look like nothing is happening when you type the password (there will be 
no starts/dots showing hidden password entry). This is normal. Simply type (or copy/paste) your password and press Enter.

You should see the following welcome screen:

![](https://github.com/jfgout/AppliedGenomics/blob/master/img/Screenshot%20from%202020-01-08%2011-21-15.png)

To close the connection, simply type in the shell: "exit" and press enter.

Congratulations, you have successfully completed your first shell command line operations!

# 1.3: Connecting without typing this long password.

A long (12+ characters) is important for security reasons, but it can be really annoying to type! You can log into the server using a key system to avoid having to type your password. For Windows users, this option was probably offered to you by MobaXterm.
For MacOS users, you can follow the instructions from this website: https://www.ssh.com/ssh/keygen/ or https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2


# 2. First steps in the shell:


A good resource for learning the shell: http://linuxcommand.org/lc3_learning_the_shell.php

We will perform the first shell exercises locally (= on your computer, by opposition to on the supercomputer) so that you can see the results with your computer's graphical interface.

# 2.1: Hello world.

Let's start with the classic "Hello World" command. Type the following command in the terminal:

**echo Hello World**

What was the result of this command?

Now, try to type the following command in the terminal:

**Hello World**

What was the result of this command?

Now, press the up arrow on your keyboard, once, twice, ... This will recall the last commands typed in the terminal. Remember this shortcut, it will be extremely useful.

# 2.2: File system organization

Corresponding tutorial: http://linuxcommand.org/lc3_lts0020.php

Just like the file explorer (Finder on MacOS, Windows File explorer on Windows) allows you to navigate the file system, you can navigate the file system in the terminal using a few commands.

Let's start with **pwd** (Path to Working Directory). This command will display the current working directory. Type **pwd** in your terminal and observe the result.

To list the files (and folders) present in the working directory, type the command **ls** and observe the result.

The third command we will learn in this section is **cd** (change directory). Odds are your current working directory is your home directory (default) which should contain a folder named "Desktop". To move into the Desktop folder, type: **cd Desktop**

After changing the working directory to the Desktop, type the following command to create a folder "test" on your Desktop:

**mkdir test**

You should see the folder test created on your Desktop. Now, move into the test folder and create a sub-folder "sub-test". Create an empty file named "file1" with the command: **touch file1**
Use your computer's graphical interface to visualize the result of these commands.

To change the working directory back to the Desktop, you'll need to move up to the parent directory (you are currently in "test", which is a subfolder of Desktop). This can be done with the following command: **cd ..**

Removing the "test" folder and all its content (**be very careful with this command, there is no "undo" when deleting files/folders in the shell)**: **rm -rf test**


Exercise: use the commands mkdir and cd to create a tree-like pattern of folders for storing movies according to their type and year of release as shown below.


