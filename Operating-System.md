- what is os?
- kernel + other 


### System calls

- interface to kernel, to call some kernel functionality(kernel mode) from user app(user mode)
- syscalls can be used to invoke kernel functions related to Process Management, Memory Allocation, Filesystem changes, Security, Networking etc
      
example
```
write(fd,"hello",s)
```

```mermaid
graph TD;

    syscall --> TRAP
    TRAP --> trasp-dispatch 
    trasp-dispatch -->  kernel_code 

```
since TRAP is assembly code how does syscall executes TRAP??

```
printf("hello world")

```

```mermaid
graph TD
      printf --> std_c_lib 
      std_c_lib --> syscall_lib 
      syscall_lib --> kernel_mode

```

### Emulators

**Qemu** - Software that acts like a real PC 

|Guest OS|\
|QEMU|\
|Linux|\
|HW|


How does it work?

Registers
```
int32_t regs[8];

#define REG_EAX 1;
#define REG_EBX 2;
#define REG_ECX 3;
...
...
int32_t eip;
int16_t segregs[4];
...
...

```
Main Memory
```
char mem[256*1024*1024];
```

Simple Emulator steps

```
for(;;){

  read_instruction();
  switch(decode_instruction_opcode()){
  case OPCODE_ADD:
       int src = decode_src_reg();
       int dst = decode_dst_reg();
       regs[dst] = regs[dst]+ regs[src];
       break;
  case OPCODE_SUB:
      int src = decode_src_reg();
      int dst = decode_dst_reg();
      regs[dst] = regs[dst]- regs[src];
      break;


  }

  eip += instruction_length;

}

```

**Hard Drive** Allocate a large file in the underlying OS\
**VbA Display** Draw in underlying OS window\
**Keyboard** Hosts keyboard\
**Clock** Use Hosts clock

### 4.1 Shell

It is user program, gives command line interface(CLI) for multiple capabilities 
```
list directory 
ls
redirection
ls > output
pipe
ls | wc -l 
```   
Terminal Vs Shell ??\
How does shell works?\
Lets say we want to list directory content?
shell ----> fork()----> exec(/bin/ls)

fork()
```
return 0 to the child 
child pid to the parent
copies user memory
copies kernel data structures
stdin : 0
stdout : 1
stderr : 2
child inherits stdin & stdout,stderr

parent process run wait() & go in waiting state till the process finish

```
can wait() works on future child process && finished child process?? Yes

**Implementing Pipeline ls| wc -l**
It uses pipes kernel feature\
```
shell --> pipe--> fork() ---> close(0) ---> close(pipe write fd) --> dup(0,pipe read fd) --> exec("wc -l")
              --> fork() ---> close(1) --->close(pipe read fd) --> dup(1, pipe write fd) --> exec("/bin/ls")   

```

### 4.2 OS organization

 
