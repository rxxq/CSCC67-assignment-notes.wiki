So I think the standard structure of the functions in `pid.c` are like this:

```C
// Public function
void pid_stuff(){
    lock_aquire(pid_lock);
    // do stuff with pi_functions (these are private functions)
    lock_release(pid_lock);
    return;
}
// Private function
void pi_stuff(){
    KASSERT(lock_do_i_hold(pidlock));
    // do stuff with pidinfo
    return;
}

```