# Table of Contents

## Chapter 1. Processes

# Chapter 1. Processes

## Getting information about running processes

### ## Linux 

Command: `ps`

ps command without arguments produces very rudimentary information. Here is extract from the man page:

`By default, ps selects all processes with the same effective user ID (euid=EUID) as the current user and`
       `associated with the same terminal as the invoker.  It displays the process ID (pid=PID), the terminal`
       `associated with the process (tname=TTY), the cumulated CPU time in [DD-]hh:mm:ss format (time=TIME), and`
       `the executable name (ucmd=CMD).  Output is unsorted by default.`

If the ps command was the first command run in console window then the output will look like:

`igor@igor-MacBookPro:~$ ps`  
    `PID TTY          TIME CMD`  
   `4383 pts/0    00:00:00 bash`  
   `4394 pts/0    00:00:00 ps`  

The bash is the process which starts when a new console windows (terminal) is started. And ps is a process which executes the ps command.
From PID number values we can see that bash was started earlier than ps. In fact
`ps -f` (give more info in extra columns) shows that bash is a parent process for ps:

`igor@igor-MacBookPro:~$ ps -f`  
`UID          PID    PPID  C STIME TTY          TIME CMD`  
`igor        4383    4342  0 11:22 pts/0    00:00:00 bash`  
`igor        4472    4383  0 11:37 pts/0    00:00:00 ps -f`  

PPID (parent process id) of `ps -f` 4383 = PID of bash.

If we open another terminal and run the same command the output will look similar but different as each terminal will create separate set of processes:

`igor@igor-MacBookPro:~$ ps`  
    `PID TTY          TIME CMD`  
   `4433 pts/1    00:00:00 bash`  
   `4448 pts/1    00:00:00 ps`  

To see all processes running in system we need to use an additional '-f' flag: 

`UID          PID    PPID  C STIME TTY          TIME CMD`  
`root           1       0  0 08:57 ?        00:00:03 /sbin/init splash`  
`root           2       0  0 08:57 ?        00:00:00 [kthreadd]`  
`root           3       2  0 08:57 ?        00:00:00 [rcu_gp]`  
`root           4       2  0 08:57 ?        00:00:00 [rcu_par_gp]`  
`root           5       2  0 08:57 ?        00:00:00 [slub_flushwq]`  
`root           6       2  0 08:57 ?        00:00:00 [netns]`  
`root           8       2  0 08:57 ?        00:00:00 [kworker/0:0H-events_highpri]`  
`root          10       2  0 08:57 ?        00:00:00 [mm_percpu_wq]`  
`root          11       2  0 08:57 ?        00:00:00 [rcu_tasks_rude_]`  
`root          12       2  0 08:57 ?        00:00:00 [rcu_tasks_trace]`  
`root          13       2  0 08:57 ?        00:00:00 [ksoftirqd/0]`  

What are other useful flags of 'ps' command?
How process ids are assigned? 
Why CPU time is all zeroes?
What processes are started at startup?
What processes are started for a current user?
What is description of each process?
What is terminal?
Why there is ? as terminal?
What is 'C' and 'STIME' columns?
