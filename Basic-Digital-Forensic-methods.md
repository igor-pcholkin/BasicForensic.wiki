# Table of Contents

## Chapter 1. Processes
## Chapter 2. System Files
## Chapter 3. Network connections

# Chapter 1. Processes

## Getting information about running processes

### Linux 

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

(PPID (parent process id) of `ps -f` 4383 = PID of the bash process).

#### Another terminal

TTY column shows a name of terminal which started the process (pts/0).

If we open another terminal and run the same command the output will look similar but different as each terminal will create separate set of processes:

`igor@igor-MacBookPro:~$ ps`  
    `PID TTY          TIME CMD`  
   `4433 pts/1    00:00:00 bash`  
   `4448 pts/1    00:00:00 ps` 

In the new output we can see that terminal name changed to pts/1 and also ids of processes which started within the terminal.

#### CPU usage of a process

The "C" column shows how much time (ratio as integer percent) a process spends really executing CPU instructions comparing to total execution time of the process. Most values are 0 because lifetime of each process usually is much more than period of time when process actively uses CPU. Also the number depends on how much process performs a data processing comparing to time when it waits for I/O operation (disk/network read or write) to complete.

#### Start time of the process

Shown in STIME column. Depending on when exactly process started it can show only either the time (only) or the date or the year.
To show full time (date + time) of the process it is needed to include lstart (STARTED) column to the output, e.g.

`ps -e -o pid -o args -o lstart`

#### Execution time of a process

Another option we can ask what time actually is shown in the TIME column and why is all zeros?
The time shown here is a "cumulative execution time" of process given in days:hours:minutes. In given case execution of each process took less than a 1 minute so it rounded down to 0. (Execution here counts only active execution time, when process actually executes any cpu instructions and not just sits idle in memory).
The following article https://askubuntu.com/questions/1275723/why-is-the-time-000000-for-bash-process-in-ps-command 
shows how to obtain process execution time in milliseconds. Basically the information can be read from a low level /proc/$pid/stat file:  
`igor@igor-MacBookPro:~$ getconf CLK_TCK`  
`100`  
`igor@igor-MacBookPro:~$ cat /proc/4433/stat |more`  
`4433 (bash) S 4342 4433 4433 34817 5295 4194304 1086 6638 0 0 0 1 17 7 20 0 1 0 907807 14270464 1354 18446744073709`  
`551615 93981031849984 93981032763149 140723668330208 0 0 0 65536 3686404 1266761467 1 0 0 17 3 0 0 0 0 0 9398103300`  
`7792 93981033055824 93981042782208 140723668331038 140723668331043 140723668331043 140723668332526 0`  

In the example above first we determine how many ticks per second are performed by an internal system clock (CLK_TCK).
Then from the stat command response we are interested in 13th and 14th column (starting from 0 index) which are "utime" and "stime" values.
These values show how much time process spent in user and kernel modes respectively (0 and 1 in our case).
Now we can calculate total execution time of the process using the formula:  
`let cputime=(utime + stime)*1000/clk_tck`  
replacing with exact numbers it is about:  
`(0 + 1) * 1000 / 100 = 10 milliseconds`  

More detailed expanation of /proc/$pid/stat file can be found using `man 5 proc` command (the `/proc/[pid]/stat` section).

#### Seeing all processes in a system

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

#### Showing process tree

It's more convinient to see entire process tree. It can be done by using '-H' flag:
`igor@igor-MacBookPro:~$ ps -efH`  
`...`  
`igor        2011    1206  0 08:57 ?        00:00:04     /usr/libexec/xdg-desktop-portal-gtk`  
`igor        4342    1206  0 11:22 ?        00:00:25     /usr/libexec/gnome-terminal-server`  
`igor        4383    4342  0 11:22 pts/0    00:00:00       bash`  
`igor       11255    4383  0 23:10 pts/0    00:00:00         ps -efH`  
`igor        4433    4342  0 11:28 pts/1    00:00:00       bash`  
`igor       11229    4433  0 23:08 pts/1    00:00:00         man ps`  
`igor       11237   11229  0 23:08 pts/1    00:00:00           pager`  
`igor       11173    4342  0 22:56 pts/2    00:00:00       bash`  
`...`  
It's interesting to note from the output that `bash` in each previously open terminals was started by a common `gnome-terminal-server` process.

TODO:
What are other useful flags of 'ps' command?
How process ids are assigned? 
Why CPU time is all zeroes?
What processes are started at startup?
What processes are started for a current user?
What is description of each process?
What is terminal?
Why there is ? as terminal?
What is 'C' and 'STIME' columns?

## Monitoring changes in a list of running processes

It is useful to have a "baseline" or a "reference snapshot" of a system state to be able compare to.
It can be done for various reasons including tracking fluctuations or deviations from normal state in performance or security.
In this case we are interested in taking snapshot of currently running processes. In future we can take another snapshot it order to determine which processes negatively affect perofrmance or suspects of malicious activity.
Snapshots are taken as easily as execution of the following command:
`ps -e -o pid -o args > ps1`  
The command takes a current list of processes and writes it to the file ps1. For simplicity we are interested only in process id and command line of the process, hence use of the "-o" option with corresponding values.
Somewhere in future we can take another snapshot using similar command:
`ps -e -o pid -o args > ps1`  
Then compare results with a built in "diff" command:  

`igor@igor-MacBookPro:~$ diff --suppress-common-lines -y ps1 ps2`  
    `199 [kworker/6:1H-kblockd]				      |	    199 [kworker/6:1H-events_highpri]`  
    `265 [kworker/3:1H-kblockd]				      |	    265 [kworker/3:1H-events_highpri]`  
    `267 [kworker/5:1H-kblockd]				      |	    267 [kworker/5:1H-events_highpri]`  
    `274 [kworker/2:1H-events_highpri]			      |	    274 [kworker/2:1H-kblockd]`  
   `3802 [kworker/2:2-mm_percpu_wq]			      |	   3802 [kworker/2:2-events]`  
  `11541 [kworker/1:0-mm_percpu_wq]			      |	  11541 [kworker/1:0-events]`  
  `65134 bash						      <`  
  `65625 man ps						      <`  
  `65633 pager						      <`  
  `65801 [kworker/u16:1-events_unbound]			      |	  65801 [kworker/u16:1-writeback]`  
  `66240 [kworker/0:0-mm_percpu_wq]			      |	  66240 [kworker/0:0-events]`  
  `66349 ps -e -o pid -o args				      |	  66350 ps -e -o pid -o args`  

The view above shows side-to-side differences between ps1 and ps2 snapshots (at the left and right side respectively).  
The marker "|" shows how previously running process changed,  
">" - shows new processes,  
"<" - shows terminated processes.  

From the output above we can notice two things:
- Changed details for kworker process (more on it later)
- Some processes (bash, man, pages were terminated after closing a terminal window)


