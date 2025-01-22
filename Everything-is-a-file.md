### Everything is a file!

**Everything in Linux is represented by a file descriptor**
* everything from processes to USB ports to files and Directories

**Linux has many techniques to process file descriptors**
* one technique is input and output redirection

With a ternimal your keyboard sends a program input, and a program outputs data to the screen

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