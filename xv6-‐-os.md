### Operating System Interface

- OS abstract system hardware and provide interface to apps to interact with different subsystems
- running program, called process, has memory containing instructions, data, and a stack. 
- Processes use system call(syscall) to use kernel functionality
- user space vs kernel space
- kenel uses hardware protection provided by different CPUs, to run its code privileged mode. 
- Different kernel features : process & memory management, file descriptors, pipes and file system management

---

### Process and Memory

- Process ( instructions, data and stack ) and per-process state private to kernel
- Kernel allocates PID ,process identifier, to each process
- fork() is used to create new process & exec() is used to load process file
- why fork() and exec() are not combined in single syscall?


### I/O and File Descriptors 

- A file descriptor is a small integer representing a kernel-managed object that a process may read from or write to
- per-process table
- 0 : standard input, 1 : standard output, 2 : standard error
- close system call releases a file descriptor, making it free for reuse by a future open, pipe, or dup system call
- A newly allocated file descriptor is always the lowest numbered unused descriptor of the current process. 
- it is helpful to keep fork and exec , shell has a chance to redirect the child's I/O without disturbing the I/O setup of the main shell


**Pipes**

- A pipe is a small kernel buffer exposed to processes as a pair of file descriptors, one for reading & one for writing
- pipe vs tmp files : pipes automatically clean themselves, pipes can pass arbitrarily long streams of data , pipes allow for parallel execution of pipeline stages, while the file approach requires the first program to finish before the second starts.



**File System**

- why sudo escalation does not work with cd??
- The Unix system call interface has been standardized through the Portable Operating System Interface(POSIX) standard. 


---

### OS organizations

- Monolithic kernel : If all the os code runs in privileged mode then that kernel is called monolithic
- Micro Kernel : Some of the OS code runs in user mode as servers, app connect to these server processes to interact with OS. This way of organizing OS is called Micro Kernel architecture.



**Process Overview**






