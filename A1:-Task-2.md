So I think the standard structure of the functions in `pid.c` are like this:

```C
// Public function
void pid_stuff(){
    lock_aquire(pid_lock);
    // do whatever we need to do using
    // the private functions (start with pi_)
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