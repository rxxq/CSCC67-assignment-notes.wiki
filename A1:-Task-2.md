### Extending the Thread System

#####Standard structure of the functions in `pid.c`:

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

##### How to sleep/wake a thread
[This page](http://www.linux-tutorial.info/modules.php?name=MContent&pageid=84) explains wait channels (in linux)
 * When a thread sleeps, it puts itself in what is called a "wait channel" (wchan for short).
 * When an event associated with a wait channel happens, all threads in the wait channel wakes up.

In OS/161:
 * The wait channel is a shared resource among all threads sleep in it, so it's necessary to use `wchan_lock` and `wchan_unlock` to access it
 * All wchan functions are found in thread.c 

