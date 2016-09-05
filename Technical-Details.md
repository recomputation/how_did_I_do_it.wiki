# Technical details
Currently only works on Linux due to accessibility of ptrace.

Utility of run as an observer and it gets notified on each instance when a syscall is made. At that point the utility inspects the syscall and the contents of the stack and based on that makes a decision weather it is a dependency. E.g. if it is a open syscall it is not necessarily a dependency, but if it is a read then it is. 