main.c
* kmain
* boot

menu.c
* menu
* menu_execute
* cmd_dispatch: looks up the function in cmdtable
* "p" -> cmd_prog

thread.c
* thread_fork
    
menu.c
* cmd_progthread

runprogram.c
* runprogram
    
load_elf.c
* load_elf

?
* enter_new_process
    
User program is running ...
User calls a system call -> (userland libraries)-> exception is raised

trap.c
* mips_trap: If exception code is EX_SYS call syscall
    
syscall.c
* mips_syscall: switch to appropriate function implementing syscall