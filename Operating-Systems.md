- what is os?
- kernel + other 


### System calls

- interface to kernel, to call some kernel functionality(kernel mode) from user app(user mode)
- syscalls can be used to invoke kernel functions related to Process Management, Memory Allocation, Filesystem changes, Security, Networking etc
      
example
```
write(fd,"hello",s)
```
syscall --> TRAP --> trasp-dispatch --> load appropriate kernel code \
since TRAP is assembly code how does syscall executes TRAP??

```
printf("hello world")

```
printf --> std c lib --> syscall lib --> switch to kernel mode\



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


