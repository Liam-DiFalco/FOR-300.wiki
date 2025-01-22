### Everything is a file!

**Everything in Linux is represented by a file descriptor**
* everything from processes to USB ports to files and Directories

**Linux has many techniques to process file descriptors**
* one technique is input and output redirection

### With a terminalyour keyboard sends a program input, and a program outputs data to the screen

**IO streams: Stdin, Stout, stderr**
* Standard input in
* standard output
* Standard Error

Stdin is how a program normally inputs data

regular text output is stdout

any errors produced are sent to stderr

Most programs on the terminal output text
* this is because Linux will direct the stdout is sent to the terminal that ran through the cmd

You can redirect STDOUT though!
* modifiers can change where the data goes, common examples include ">" which will redirect stdout to whatever file descriptor is after the modifier
* you can also redirect stdout ro a device rather than a file
  * EX: cat file.txt > /dev/null/

### /DEV/NULL/ is a virtual device attached to the system that is just to discard data

You will only really ever see stderr during errors
Error and output share the same display target
* this can make it difficult to decipher between stdout and stderr
This will output if the program delivers anything other than the suspected result
* figuring out the difference between the two can help massively with troubleshooting

### Redirecting IO Streams
File descriptors can be represented in numerical value before the modifier to control the IO stream to redirect

Stdout is represented with '1'before the '>'

stderr is represented with '2' before the '>'
* EG:
  * ls -l /etc/hosts /tmp/nosuchdir 2> example.txt
  * cat example.txt
    * "cannot access /tmp/nosuchdir/ file or directory does not exist"

### pipes

A pipe is represented by a | in linux

A pipe will redirect stdout of one command into another

**pipes the output of a command into another command (allows for two or more commands to be run in a sequential order)**

### touch

mkdir can be used to create firectories
touch creates a file
* touch file.txt
you can copy files and directories with cp
move files and directoires with mv
* duh
