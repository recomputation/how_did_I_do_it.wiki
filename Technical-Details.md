# Technical details
Currently only works on Linux due to accessibility of ptrace.

Utility of run as an observer and it gets notified on each instance when a syscall is made. At that point the utility inspects the syscall and the contents of the stack and based on that makes a decision weather it is a dependency. E.g. if it is a open syscall it is not necessarily a dependency, but if it is a read then it is. 

The utility is basically split into two main parts:
- [tracer.cpp](https://github.com/recomputation/how_did_I_do_it/blob/master/utility/src/tracer.cpp)
- [communicator.cpp](https://github.com/recomputation/how_did_I_do_it/blob/master/utility/src/communicator.cpp)

## Tracer
Tracer file contains all of the information required to perform the inspection of the executable. Initially 

`int trace(int argc, char **argv, char* start_pwd, bool verbose){`

is invoked which internally spawns additional thread, that is going to be running the executable itself. The parent goes into 

`int exec_trace(pid_t child, char* start_pwd, bool verbose){`

Where the tracing of the child takes place. The tracing of the child consists of multiple steps: 
- `waitpid(child, &status, 0);` 
- * Wait for the child to begin the execution
- ` ptrace(PTRACE_ATTACH, child, NULL, NULL);`
- * Attach itself to the child process
- `ptrace(PTRACE_SETOPTIONS, child, 0, ptrace_options);`
- * Set the tracing options for the child. In our case the options are defined in the header file [tracer.h](https://github.com/recomputation/how_did_I_do_it/blob/master/utility/headers/tracer.h#L6) and equal to `PTRACE_O_TRACESYSGOOD | PTRACE_O_TRACEFORK | PTRACE_O_TRACECLONE | PTRACE_O_TRACEVFORK | PTRACE_O_TRACEEXIT`
- * The explanation for the flags is available [here](http://man7.org/linux/man-pages/man2/ptrace.2.html), but generally mean get the syscalls for all of syscalls along with FORKS/VFORKS and CLONES. 

After that is done, the utility goes into the loop, where it starts processing the syscalls and responding to them.

For the particular syscalls there are particular call-back methods are defined, in particular, currently there are methods for the following syscalls:
- **SYS_open**: Open of a handle
- **SYS_close**: Closing of a handle
- **SYS_read**: Reading from a particular handle
- **SYS_write**: Writing to a particular handle
- **SYS_rename**: Renaming of a particular file
- **SYS_chdir**: Change of the current working directory
- **SYS_dup2**: Redirect of a particular stream

For each of the listed above syscalls a call back is invoked and the stack contents get checked. The information gets put into the internal data-structure. All of the listed above callback functions internally sanitize the data from the stack and invoke the callback methods defined in the - [communicator.cpp](https://github.com/recomputation/how_did_I_do_it/blob/master/utility/src/communicator.cpp)

## Communicator
Communicator has the methods that are invoked given the sanitized data. The reason for those methods to be externalized is the fact that it is possible to change the methods to support network communication. Alongside with that, communicator is responsible for writing the recipe into the file system.

Communicator replies to the events in the following manner:
- On reads it assumes that the process is dependent on a file
- On write it assumes that the outfile depends on the current executable

and keeps all of the file versions open/close in the folder specified in the config file.
All of the file versions are being saved in the folder and are referenced by the recipes that are located in another folder. The recepies themselfs contain the information in the line-by-line form and look in the following manner:
- "outfilename"
- "original folder"
- "command executed"
- "dependency-filename read-sha512 written-sha512 permissions"


All of the information is then cross referenced with the files that are stored in the fd and the user is asked if he is willing to check build a file or simply copy it over.
