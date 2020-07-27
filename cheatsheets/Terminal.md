It's good to become familiar with the terminal and its commands sooner rather than later, as this will be the only way for you to interact with any webservers you need to set up and configure.

All the examples below are very simple use cases od these commands to get you started. To get more information you can always run `command_name --help` to show all the options right there in the terminal.

## Contents <!-- omit in TOC -->
- [Dealing with files](#dealing-with-files)
- [Dealing with directories](#dealing-with-directories)
- [sudo](#sudo)
- [Connectivity](#connectivity)

## Dealing with files

For creating, copying, moving and removing files and folders, you will need to use these commands.
```bash
# Creating files
touch /path/to/file
# Opening files
nano /path/to/file
# Reading out the content of files
cat /path/to/file

# Copying files
cp /path/to/file /path/to/destinaton
# Moving files
mv /path/to/file /path/to/destinaton

# Removing files
rm /path/to/file
```

## Dealing with directories
```bash
# Creating directories
mkdir /path/to/directory 
# Removing empty directories
rmdir /path/to/directory
# Removing non-empty directories
rm -R /path/to/directory

# Changing into directories
cd /path/to/directory
# Changing into the previous directory
cd -
# Changing to user's home directory
cd

# printing the current working directory
pwd

# Liting the content of the current working directory
ls
# listing the content of any directory
ls path/to/directory

# Copying directories
cp /path/to/folder /path/to/destinaton/foldername
# Moving directories
mv /path/to/folder /path/to/destinaton
```


## sudo
`sudo` is a very powerful command, it stands for `superuser do` and when put before any command, makes it so the command is not executed by your regular user, but rather by a superuser or root. Think of it as "run as administrator" on windows or "enter your password to allow this" on mac. You often need this when setting up a webserver because you need to go into configuration and settings. However, it is very important to only use sudo when it is really needed, because you can break a lot, and I really mean a lot, when using it in error. When using sudo to create files, these files are owned by root and this can cause issues later on when tryingn to access these files with a different user or program. There are ways to fix most of the things caused by using sudo mistakenly but there is no need to create more work for yourself.

## Connectivity
```bash
# Checking if a machine is reachable through the internet
ping 192.168.178.1

# Checking for open ports on a machine
nmap 192.168.178.1

# Performing a simple get request on an ip address or url
curl 192.168.178.1

```