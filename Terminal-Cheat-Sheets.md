### Cheat Sheet for Terminal Commands!
<p>This guide is made to provide a list of commonly used terminal commands with a brief description.</p>

#### Manual: man
<p>For all the commands below, we can use the `man` command to view awesome documentation/info. This command provides you with the name, synopsis, description, and a list of flags that can be attached.</p>

**Example**
```
$ man ls
NAME
     ls -- list directory contents

SYNOPSIS
     ls [-ABCFGHLOPRSTUW@abcdefghiklmnopqrstuwx1] [file ...]

DESCRIPTION
     For each operand that names a file of a type other than directory, ls displays...

     The following options are available:

     -@      Display extended attribute keys and sizes in long (-l) output.

     -1      (The numeric digit ``one''.)  Force output to be one entry per line.  This is the default when output is not to a terminal.

     -A      List all entries except for . and ...  Always set for the super-user.
     ...
```

#### Change Directory: cd
<p>Change directories with **cd** by specifying paths.</p>

* `$ cd ~ (or $HOME)`
    * goes to home directory
* `$ cd ..`
    * moves up a directory
* `$ cd {directoryName}`
    * moves into directory in current folder

#### List Files: ls
<p>Displays a list of contents in directory.</p>

* `$ ls`
    * Displays current directory
* `$ ls {Path}`
    * Displays directory specified by the path
* `$ ls -a`
    * Includes hidden items in display
* `$ ls -l`
    * Displays read, write, and execute permissions on files
* `$ ls -la`
    * Includes hidden items

#### Make Directory: mkdir
<p>Creates a new directory.</p>

* `$ mkdir {directoryName}`
    * Creates a directory in current directory
* `$ mkdir {directoryName1} {directoryName2} {directoryName3}`
    * Creates multiple directories in the current directory
* `$ mkdir -p {parentDirectory}/{childDirectory}`
    * The p flag allows you to create multi-levels of new directories
* `$ mkdir {Path}/{directoryName}`
    * Creates a directory at specified paths

#### Create a File: touch
<p>touch creates a new file if it doesn't exist or updates the time stamp of an existing file.</p>

* `$ touch {fileName}`
    * Creates a new file.
* `$ touch {fileName 1} {fileName2} etc`
    * Creates multiple Files

#### Copy: cp
<p>Creates a copy of file or directory in the working directory</p>

* `$ cp -i {filename} {newFileName}`
    * The flag checks to see if the newFileName already exists within the current directory. If it does exist, you will be prompted to overwrite the existing file or not. Without the i tag, an existing file with the newFileName will be overwritten without a prompt. BE CAREFUL
* `$ cp -i {filename} {Path}`
    * Move copied file into another directory, name remains the same as original
* `$ cp -i {filename} {Path}/{newFileName}`
    * Move copied file into another directory, name changes to newFileName

#### Remove: rm
<p>Remove files and directory</p>

* `$ rm {fileName}`
    * Deletes file
* `$ rm -rf {directoryName}`
    * For directories we need to use the r and f flags. r stands for recursive, anytime you are trying to remove a folder with contents, you must use r. f stands for force, to force remove directive. Use `man rm` for more info!

#### Move or Rename: mv
<p>Move files and directories to new directives or rename them in the working directory.</p>

* `$ mv {fileName} {newFileName}`
    * If a path to a different directive is not specified, `mv` works as a renaming command.
* `$ mv {fileName} {Path}`
    * When a new path is specified, the designated file will be moved from the current working directive to the new location
