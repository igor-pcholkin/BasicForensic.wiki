# Table of Contents

## Introduction
## Chapter 0. Quick overview of tools
## Chapter 1. Overview of Processes
## Chapter 2. Description of common processes
## Chapter 3. Overview of kernel
## Chapter 4. System Files
## Chapter 5. Environment Variables
## Chapter 6. Application Files
## Chapter 7. Disks
## Chapter 8. Network connections

# Introduction

In today's digital age, computers have become an integral part of our lives. We use them for work, communication, entertainment, and much more. With the increasing amount of sensitive information stored on our computers, it has become crucial to ensure that our computers are secure. One way to achieve this is by having a proper understanding of the internals of how computers work.

Knowing how computers work internally can help us identify vulnerabilities and potential security threats. By understanding the different layers of the computer system, such as the hardware, operating system, and software, we can better protect ourselves against malicious attacks and data breaches.

A primary focus of this book is system software running on our desktop computers and data associated with it. We will explore different components of it: processes, files, disks, kernel, network - all the main components which allow for operating system to operate. Good understanding of internals of these components and how they operate together is important for overall security of our computer. We will focus on internals of two main oeprating systems used on desktop computers: Windows and Linux. Information related to Linux mostly will apply to Mac OS as well.

Whether you're a beginner or an experienced computer user, this book will provide you with the necessary knowledge and skills to ensure your computer is secure. So, join us on this journey to explore the intricacies of local computer security!

# Chapter 0. Quick overview of tools

## Awk

Awk is a powerful text processing tool and language for easy text manipulation. It can search and extract pieces of information from an arbitrary text. Basic building blocks of awk are fields, rules, actions and patterns. To process text we write awk programs enclosed within single brackets.
Let's quickly review these terms using example where we will process contents of 'ls' (list files) command.
Using `ls -al` command will produce the following result:

`-rw-rw-r--  1 igor igor   173 янв 12 17:21  pp`  
`-rw-r--r--  1 igor igor   839 мар 23 08:38  .profile`   
`drwxrwxr-x  3 igor igor  4096 апр  1 09:18  Projects`  
`-rw-rw-r--  1 igor igor 18845 апр 23 10:26  ps1`  
`-rw-rw-r--  1 igor igor 18794 апр 23 10:27  ps2`  
`-rw-rw-r--  1 igor igor 18431 апр 23 11:27  ps3`  
`-rw-rw-r--  1 igor igor 14142 апр 24 21:16  ps4`  

Suppose from the output above we are only interested in only file/directory name and the size. Also the size should be more than 1000 bytes.
We can achieve this with the following command:  

`ls -al | awk '$5 > 1000 {print $9,":",$5}'`  

Now the output is the following:  

`Projects : 4096`  
`ps1 : 18845`  
`ps2 : 18794`  
`ps3 : 18431`   
`ps4 : 14142`  

We used `pattern` $5 > 1000 to filter values of 5th numbered `column` (starting from 1) and perform the `action` "print" on filtered result.
Together pattern and action formed a `rule`. In given case there were a single rule but potentially there could be given several ones.
Comprehensive description of awk is out of scope for this book, for more information can take a look here: https://www.gnu.org/software/gawk/manual/gawk.html .

## Diff
TODO

# Chapter 1. Overview of Processes

In order to ensure the security of your computer, it is important to have a clear understanding of the processes that are running on it at any given time. The list of currently running processes can provide crucial insights into the activities of your computer and can help you identify any malicious software that might be running.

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

#### Terminals

TTY column shows a name of terminal which started the process (pts/0).

Historical note:
`TTY literally stands for teletypewriter - a specific hardware device (also called teleprinter or teletype) which consisted of keyboard and printer: operator used keyboard to send text characters to remote device, data received back were printed on a paper. A primary application for such devices was telegraphy: a remote system usually was just another teleprinter so basically two human operators talked each to other both using teleprinters. Later a primary application of such devices changed from telegraphy to computing so instead of connecting teletype to another teletype it became more common to connect teletype to a remote computer. Before personal computers became mainstream it was common that a single computer was shared simultanously by multiple operators connected to it by physical teletypes.
Later teletypes themselves evolved so that printers were replaced by hardware monitors and electronics to emulate real teletypes so also changed their name becoming hardware "terminal emulators".
Nowadays TTY is a synonym of terminal - any text based device (both hardware or software emulator) intended to receive character data from and send characters to external or internal (mostly computing) systems.`

In ps output it is possible to see "tty" and "pts" as values of the TTY column.

'tty' are virtual hardware terminals which emulate terminals directly attached to a computer. On Linux there are usually 6 text mode terminals used for administrative purposes in environments which either don't support graphical UI or have temporary problems with it. On environments which do support graphics UI there is additional graphics based terminal running X server (e.g xorg). For applications running "inside" tty terminals value of TTY column will be tty1, tty2 etc. 

'pts' stands for "pseudo terminal slave" or just pseudo terminals. 
They are virtual software terminals which either can be created and accessed either locally or remotely. They are accessed locally when  user opens a graphical terminal application to run shell commands locally. Unlike TTYs, which are typically reserved for system administration tasks and are not shared among multiple users, PTSs can be also accessed remotely and by multiple users simultaneously, making them useful for tasks such as remote login sessions. 

Both 'pts' and 'tty' type terminals are not associated with dedicated hardware devices however still have associated files attached to them e.g. /dev/pts/1 or /dev/tty1.

A `tty` command can be used to display name of virtual terminal which hosts shell in which the tty command is executed:

`igor@igor-MacBookPro:~$ tty`  
`/dev/pts/1`

Reference of other possible common values which can be seen in TTY column:  

"?" - the process does not have a controlling terminal  
"ttyS" - the process is running on a serial port  
"ttyUSB" - the process is running on a USB serial device  
"ttyACM" - the process is running on an ACM (Abstract Control Model) device, which is used for USB modem emulation  

#### Opening another terminal

If we start another terminal application and run the same `ps` command the output will look similar as `ps` command executed previosly but different as each terminal will create separate set of processes:

`igor@igor-MacBookPro:~$ ps`  
    `PID TTY          TIME CMD`  
   `4433 pts/1    00:00:00 bash`  
   `4448 pts/1    00:00:00 ps` 

In the new output we can see that terminal name changed to pts/1 and also ids of processes which started within the terminal.
pts/1 is a new virtual software terminal.
It is possible also to run processes under virtual hardware terminals which can be started or switched to using keyboard combinations Alt+Ctrl+Fn , where n is between 1 and 7. 

#### Cumulated CPU time

Another question we can ask what time actually is shown in the TIME column and why is all zeros?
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

#### CPU utilization of a process

The "C" column shows how much a process is cpu-bound. The value is a ratio of time (integer percent) when process really performs CPU instructions within a time interval. It is common that a process most of time doesn't execute CPU instructions but just sits idle e.g. waiting for I/O operation to complete. So for most processes a value of this column is 0 (truncated integer).
Using previously described awk command we can easily identify all processes with a non zero CPU utilization:  

`igor@igor-MacBookPro:~$ ps -ef | awk ' > 0 {print}'`  

`UID          PID    PPID  C STIME TTY          TIME CMD`  
`igor        1984    1956  1 апр22 ?     01:17:10 /opt/google/chrome/chrome --type=gpu-process --crashpad-handler-pid=1948 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --gpu-preferences=WAAAAAAAAAAgAAAIAAAAAAAAAAAAAAAAAABgAAAAAAA4AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACAAAAAAAAAAIAAAAAAAAAABAAAAAAAAAAgAAAAAAAAACAAAAAAAAAAIAAAAAAAAAA== --shared-files --field-trial-handle=0,i,3931767864430147280,9006617364089195156,131072`  
`igor      131041    1599  1 апр24 ?     00:05:55 gnome-system-monitor`  
`igor      187010    1961 99 06:05 ?        00:07:13 /opt/google/chrome/chrome --type=renderer --crashpad-handler-pid=1948 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --lang=ru --num-raster-threads=4 --enable-main-frame-before-activation --renderer-client-id=432 --time-ticks-at-unix-epoch=-1682143028217630 --launch-time-ticks=121862878094 --shared-files=v8_context_snapshot_data:100 --field-trial-handle=0,i,3931767864430147280,9006617364089195156,131072`  
 

#### Start time of the process

Shown in STIME column. Depending on when exactly process started it can show only either the time (only) or the date or the year.
To show full time (date + time) of the process it is needed to include lstart (STARTED) column to the output, e.g.

`ps -e -o pid -o args -o lstart`  

`PID COMMAND                                      STARTED`  
`1 /sbin/init splash           Sat Apr 22 08:57:12 2023`  
`2 [kthreadd]                  Sat Apr 22 08:57:12 2023`  
`3 [rcu_gp]                    Sat Apr 22 08:57:12 2023`  

#### Seeing all processes in a system

To see all processes running in system we need to use an additional '-e' flag:

`igor@igor-MacBookPro:~$ ps -ef`

`UID          PID    PPID  C STIME TTY          TIME CMD`  
`...`  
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
`...`  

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
What processes are started at startup?
What processes are started for a current user?
Why xorg is shown in a separate terminal?

## Monitoring changes in a list of running processes

It is useful to have a "baseline" or a "reference snapshot" of a system state to be able compare to.
It can be done for various reasons including tracking fluctuations or deviations from normal state in performance or security.
In this case we are interested in taking snapshot of currently running processes. In future we can take another snapshot it order to determine which processes negatively affect perofrmance or suspects of malicious activity.
Snapshots are taken as easily as execution of the following command:
`ps -e -o pid -o args > ps1`  
The command takes a current list of processes and writes it to the file ps1. For simplicity we are interested only in process id and command line of the process, hence use of the "-o" option with corresponding values.
Somewhere in future we can take another snapshot using similar command:
`ps -e -o pid -o args > ps2`  

### Comparing snapshots of processes using diff command

`igor@igor-MacBookPro:~$ diff --suppress-common-lines -y ps1 ps2`  

`153 [kworker/4:1H-kblockd]				      |	    153 [kworker/4:1H-events_highpri]`  
`168 [kworker/u17:0-i915_flip]			              |	    168 [kworker/u17:0+i915_flip]`  
`212 [kworker/7:1H-kblockd]				      |	    212 [kworker/7:1H-events_highpri]`  
`264 [kworker/0:1H-kblockd]				      |	    264 [kworker/0:1H-events_highpri]`  
`71409 [kworker/4:2-mm_percpu_wq]			      |	  71409 [kworker/4:2-events]`  
`71414 [kworker/3:2-events]				      |	  71495 [kworker/7:2-events]`  
`71495 [kworker/7:2-mm_percpu_wq]			      <`  
`71531 [kworker/6:4-events]				      <`  
`127528 [kworker/1:0-events]				      |	 127528 [kworker/1:0-kec_query]`  
`129440 [kworker/3:0-events]				      |	 129440 [kworker/3:0-mm_percpu_wq]`  
`129446 [kworker/1:1-mm_percpu_wq]			      |	 129505 [kworker/4:1-events]`  
`129505 [kworker/4:1-kec_query]				      <`  
`130098 [kworker/u16:1-i915]				      <`  
`130236 [kworker/5:0-events]				      <`  
`130335 [kworker/u16:0-kec]				      <`  
`131713 [kworker/0:1-events]				      <`  
`131772 /opt/google/chrome/chrome --type=renderer --crashpad- <`  
`131827 [kworker/u16:3-ext4-rsv-conversion]		      <`  
`131895 [kworker/5:1-events]				      |	 131913 [kworker/3:1-kec_query]`  
`131904 [kworker/u16:2]					      |	 132780 [kworker/u16:2-events_power_efficient]`  
`131909 [kworker/0:2]					      |	 132795 [kworker/5:2-events]`  
`131910 [kworker/6:0]					      |	 132817 [kworker/u16:0-events_unbound]`  
`131911 [kworker/1:2]					      |	 132837 [kworker/6:0-events]`  
`131913 [kworker/3:1]					      |	 132857 [kworker/u16:3-events_power_efficient]`  
`131928 [kworker/5:2-events]				      |	 132902 [kworker/1:1-events]`  
`131929 ps -e -o pid -o args				      |	 132905 [kworker/5:0-events]`  
							      `>	 132923 [kworker/0:3-events]`  
							      `>	 132952 [kworker/2:1]`  
							      `>	 132954 [kworker/1:2]`  
							      `>	 132955 [kworker/7:1]`  
							      `>	 132993 /opt/google/chrome/chrome --type=renderer --crashpad-`  
							      `>	 133079 [kworker/5:1-events]`  
							      `>	 133080 [kworker/6:1]`  
							      `>	 133081 [kworker/3:2]`  
							      `>	 133082 [kworker/0:1]`  
							      `>	 133092 /opt/google/chrome/chrome --type=renderer --crashpad-`  
							      `>	 133122 /opt/google/chrome/chrome --type=renderer --crashpad-`  
							      `>	 133131 [kworker/4:0]`  
							      `>	 133133 ps -e -o pid -o args`  
 

The view above shows side-to-side differences between ps1 and ps2 snapshots (at the left and right side respectively).  
The marker "|" shows how previously running process changed,  
">" - shows new processes,  
"<" - shows terminated processes.  

From the output above we can notice two things:
- changed details for kworker process (more on it later)
- some processes were terminated and another ones started instead (kworker, ps, chrome)

### Comparing snapshots of processes using awk command

As we saw previously diff command was simple enough and yet powerful to quicky show differences between two data sets. However it has some drawbacks:
- command lines were truncated (e.g. for chrome) to fit "output zone"
- the lines at the left and right didn't match by process id, instead entire lines from the left and right side were compared. E.g. there is a process with pid 129505 in both left and right but it shown in different lines in each side

Ignoring matching pids at the left/right side could be ok but suppose it is not. In this case we can use another solution using awk command:

`igor@igor-MacBookPro:~$ awk 'NR==FNR {file1pids[$1]++;file1lines[$1]=$0;next}; file1pids[$1] == 0 {print ">",$0}; file1pids[$1] != 0 && file1lines[$1]!=$0 {printf("%-40s | %s\n", file1lines[$1], $0); }' ps1 ps2`  

`153 [kworker/4:1H-kblockd]           |     153 [kworker/4:1H-events_highpri]`  
`168 [kworker/u17:0-i915_flip]        |     168 [kworker/u17:0+i915_flip]`  
`212 [kworker/7:1H-kblockd]           |     212 [kworker/7:1H-events_highpri]`  
`264 [kworker/0:1H-kblockd]           |     264 [kworker/0:1H-events_highpri]`  
`71409 [kworker/4:2-mm_percpu_wq]     |   71409 [kworker/4:2-events]`  
`71495 [kworker/7:2-mm_percpu_wq]     |   71495 [kworker/7:2-events]`  
`127528 [kworker/1:0-events]          |  127528 [kworker/1:0-kec_query]`  
`129440 [kworker/3:0-events]          |  129440 [kworker/3:0-mm_percpu_wq]`  
`129505 [kworker/4:1-kec_query]       |  129505 [kworker/4:1-events]`  
`131913 [kworker/3:1]                 |  131913 [kworker/3:1-kec_query]`  
`>  132780 [kworker/u16:2-events_power_efficient]`  
`>  132795 [kworker/5:2-events]`  
`>  132817 [kworker/u16:0-events_unbound]`  
`>  132837 [kworker/6:0-events]`  
`>  132857 [kworker/u16:3-events_power_efficient]`  
`>  132902 [kworker/1:1-events]`  
`>  132905 [kworker/5:0-events]`  
`>  132923 [kworker/0:3-events]`  
`>  132952 [kworker/2:1]`  
`>  132954 [kworker/1:2]`  
`>  132955 [kworker/7:1]`  
`>  132993 /opt/google/chrome/chrome --type=renderer --crashpad-handler-pid=1948 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --lang=ru --num-raster-threads=4 --enable-main-frame-before-activation --renderer-client-id=410 --time-ticks-at-unix-epoch=-1682143028217630 --launch-time-ticks=118541700041 --shared-files=v8_context_snapshot_data:100 --field-trial-handle=0,i,3931767864430147280,9006617364089195156,131072`  
`>  133079 [kworker/5:1-events]`  
`>  133080 [kworker/6:1]`  
`>  133081 [kworker/3:2]`  
`>  133082 [kworker/0:1]`  
`>  133092 /opt/google/chrome/chrome --type=renderer --crashpad-handler-pid=1948 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --lang=ru --num-raster-threads=4 --enable-main-frame-before-activation --renderer-client-id=417 --time-ticks-at-unix-epoch=-1682143028217630 --launch-time-ticks=118618944415 --shared-files=v8_context_snapshot_data:100 --field-trial-handle=0,i,3931767864430147280,9006617364089195156,131072`  
`>  133122 /opt/google/chrome/chrome --type=renderer --crashpad-handler-pid=1948 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --lang=ru --num-raster-threads=4 --enable-main-frame-before-activation --renderer-client-id=419 --time-ticks-at-unix-epoch=-1682143028217630 --launch-time-ticks=118671312826 --shared-files=v8_context_snapshot_data:100 --field-trial-handle=0,i,3931767864430147280,9006617364089195156,131072`  
`>  133131 [kworker/4:0]`  
`>  133133 ps -e -o pid -o args`  

This little program shows differences in a similar format as diff did previously (using "|" and ">"). However now details of the process 129505 are shown in the same line which is useful if we are interested in how a specific process changed with time. 
Let's break down the program into parts to see how it works.
Basically it consists of three rules:  

1. `NR==FNR {file1pids[$1]++;file1lines[$1]=$0;next}`  
2. `file1pids[$1] == 0 {print ">",$0}`  
3. `file1pids[$1] != 0 && file1lines[$1]!=$0 {printf("%-40s | %s\n", file1lines[$1], $0); }`  

Each rule consists of pattern (filtering logic) and action which executes when given filter evaluates to true. 
The rules are executed in sequence and each rule processes text lines from both files ps1 and ps2 one by one. First each rule processes all lines of the file ps1 then all lines of the file ps2. 
However in given program filtering conditions and actions within rules ensure that only single rule is executed on each line.

Action in the first rule executes only for the first file. A meaning of built-in awk variables NR and FNR is the following:  
NR - number of processed lines so far (in both files)  
FNR - number of processed lines so far  
A difference between NR and FNR is that when the second file (ps2) starts to be processed the counter FNR resets to 0 while value of NR doesn't. The condition NR==FNR evaluates to true only for the first file as starting from the second file FNR will be less than NR. So the action in the first rule will execute only for the 1st file ps1. It "remembers" process with given process id where process id is taken from the 1st column ($1). For that it uses hashtable `file1pids` to incement counter corresponding to given process id. It also stores entire line ($0) inside another hashtable `file1lines`. Other 2 rules should be executed only processing the 2nd file so the final statement of the 1st action (next) allows to skip other 2 rules and go on processing the next line in file ps1.

The second rule applies only for the 2nd file (as already said) but it executes only when a line with the same pid was not encountered before (in 1st file: `file1pids[$1] == $0`). When this condition is true we print current line (`$0`) of the 2nd file as a description of new process stored in snaphot ps2 (`{print ">",$0}`).

The third rule applies only when 2 previous rules were not applied. The filtering condition here is "the same pid is encountered in second file as was previously seen in 1st file (`file1pids[$1] != 0`) however command lines don't match (`file1lines[$1]!=$0`). In this case we print the matching lines from both left (`file1lines[$1]`) and right side (`$0`) into terminal. The action shows that in awk it is possible to use the same printf function with format specifiers as in C language.

Since the command line to execute entire awk command is long I recommnd placing it into a separate script, e.g. awkdiff with the following (slightly modified) contents:

awkdiff:

`awk 'NR==FNR {file1pids[$1]++;file1lines[$1]=$0;next}; file1pids[$1] == 0 {print ">",$0}; file1pids[$1] != 0 && file1lines[$1]!=$0 {printf("%-40s | %s\n", file1lines[$1], $0); }' "$1" "$2"` 

Note that in the above script the last two $1 and $2 are included into double quotes in order to distiguish from those ones used inside awk "script" to access input line fields.

# Chapter 2. Description of common processes

## Linux

### gnome-terminal-server

`/usr/libexec/gnome-terminal-server` is a component of gnome terminal

GNOME Terminal is a terminal emulation application for the GNOME desktop environment. It allows users to interact with their computer through a command-line interface, executing text-based commands and programs.

When you open GNOME Terminal, it starts a shell session. By default, GNOME Terminal uses the bash shell, but it can be configured to use other shells as well. Also it supports remote user sessions.

GNOME Terminal also supports multiple tabs and windows, allowing users to open and manage multiple shell sessions at the same time. It also provides a range of customization options, such as the ability to change the font and color scheme, configure keyboard shortcuts, and set the terminal's behavior.

Under the hood, GNOME Terminal uses the VTE (Virtual Terminal Emulator) library to emulate a terminal. VTE provides an API for creating and managing terminal windows, and it handles the low-level tasks of processing input and output to and from the shell.

GNOME Terminal is just one of many terminal emulators available on Linux and other Unix-like operating systems. Other popular terminal emulators include Konsole, Xterm, and Terminator, each with their own set of features and capabilities.

gnome-terminal-server is a component of GNOME Terminal that provides a server process for managing multiple instances of the terminal emulator. This server process runs in the background and handles the creation and management of individual terminal windows and tabs.

When you launch GNOME Terminal, it first checks to see if the gnome-terminal-server process is running. If it is not running, it starts it up, and then communicates with it to create a new terminal window or tab as requested by the user.

The primary purpose of the gnome-terminal-server process is to optimize the performance of GNOME Terminal. By running a single server process in the background, GNOME Terminal can more efficiently manage the creation and deletion of multiple terminal windows and tabs, reducing the overall system resource usage.

In addition to managing multiple instances of GNOME Terminal, gnome-terminal-server also provides a D-Bus interface, which allows other applications to interact with GNOME Terminal programmatically. This interface can be used to create new terminal windows, tabs, and profiles, as well as to set various terminal settings such as the font and color scheme.

### init (systemd)

The init process is the first process that is executed by the kernel during the booting process. It has a process ID (PID) of 1 and serves as the ancestor of all other processes in the system.
The primary role of the init process is to initialize the system and bring it to a functional state. It is responsible for executing various startup scripts and initializing critical system components, such as device drivers, file systems, and network interfaces. The init process also manages the system's runlevel, which determines the set of services and processes that should be started during the boot process.
The "splash" argument asks to show a splash screen when starting a system.
In Linux, the system's runlevel refers to a specific operational state of the system. Each runlevel defines a different set of services, daemons, and processes that should be started or stopped when the system boots or transitions between runlevels.

Traditionally, Linux systems have used runlevels based on the System V (SysV) init system. The runlevels are represented by numbers ranging from 0 to 6, with each runlevel having a specific purpose:

Runlevel 0: This runlevel is reserved for system shutdown. When the system is switched to runlevel 0, it initiates the process of shutting down all services and processes before halting the system.

Runlevel 1: Also known as the single-user mode or rescue mode, this runlevel is used for system maintenance tasks. In runlevel 1, only a minimal set of services is started, providing a single-user environment with limited functionality.

Runlevel 2: This runlevel is typically used for multi-user mode without networking. It starts a basic set of services required for a multi-user environment but does not activate network services.

Runlevel 3: Similar to runlevel 2, this runlevel is used for a multi-user mode with networking. It starts the necessary services to enable networking functionality, allowing multiple users to log in and use the system.

Runlevel 4: This runlevel is not standardized and can be used for any custom configuration or purpose. It is not assigned any specific set of services by default.

Runlevel 5: This runlevel is typically used for a multi-user mode with networking and a graphical user interface (GUI). It starts all services from runlevel 3 and additionally launches a display manager to provide a graphical login screen.

Runlevel 6: This runlevel is reserved for system reboot. When the system is switched to runlevel 6, it initiates the process of shutting down all services and processes before rebooting the system.

To determine current runlevel use the corresponding command:

`igor@igor-MacBookPro:~/passwords$ runlevel`  
`N 5`

In Ubuntu init is a symbolic link to /usr/lib/systemd/systemd  process. It means that though conceptually init and systemd are different processes in practise systemd can replace init process - providing extended functionality.
While the init process is a standalone process that performs basic system initialization, systemd is a more comprehensive software suite that includes the init system, a service manager, a device manager, a logging system, and various other components. systemd manages the system initialization, service control, and process supervision, offering features like parallel service startup, dependency management, socket activation, and centralized logging.

### systemd

As already mentioned in the section related to init process, systemd is an actual replacement of init process on some systems including Ubuntu. However, systemd also can be run separately, with "--user" argument.
When systemd is called with the --user argument, it launches an instance of systemd that is specific to the user context, as opposed to the system context. This means that it runs services and manages resources on a per-user basis, rather than system-wide.

Here are the key differences between running systemd with and without the --user argument:

Scope: Without --user: When systemd is invoked without the --user argument, it operates in the system-wide context. It manages system-level services, handles system initialization, and oversees resources that are shared by all users.

With --user: When systemd is called with the --user argument, it operates in the per-user context. It manages user-specific services, handles user-session initialization, and oversees resources that are specific to an individual user.

Service Units: Without --user: In the system-wide context, systemd manages system service units defined in system directories such as /lib/systemd/system and /etc/systemd/system. These service units are started and stopped based on the system runlevel or target.

With --user: In the per-user context, systemd manages user service units defined in directories such as ~/.config/systemd/user or /usr/lib/systemd/user. These service units are associated with specific user sessions and are started and stopped when the user logs in or out.

Resource Control: Without --user: Systemd in the system context has control over system resources and can manage resource limits, cgroups, and other system-wide resource configurations.

With --user: When systemd is used in the user context, it manages resource limits and configurations specific to the user's session and processes. It can control per-user resource allocation, session management, and sandboxing.

### kworker

kworker is the most common entry in output of the `ps` command. This entry shows description of a process running as a kernel thread performing a kernel-specific task.

The Linux kernel itself is not a process that runs in the same way as regular user-space processes. Instead, it is loaded into memory during system startup and runs in privileged mode as a part of the operating system's kernel space.

Kernel space is a part of the computer's memory that is reserved for the kernel and its modules, drivers, and other system resources. It is separate from user space, which is where user applications and processes run.

When the kernel is loaded into memory, it sets up its data structures, initializes hardware devices, and sets up various system services. It then waits for requests from user-space processes through system calls.

When a user-space process needs to access system resources or perform privileged operations, it makes a system call to the kernel. The kernel then performs the requested operation on behalf of the user process and returns the result back to the user process.

The main purpose of kworker processes (threads) is to improve the overall performance and responsiveness of the system by offloading certain tasks from the CPU and executing them asynchronously. This helps to free up the CPU and allow it to focus on other tasks, thereby reducing the likelihood of system hangs, crashes, or other performance issues.

The kworker process is often referred to as a "thread" because it is implemented as a kernel thread in Linux. In computing, a thread is a lightweight process that can run concurrently with other threads within the same process.

Some examples of tasks that may be handled by kworker threads include disk I/O operations, network I/O, interrupt handling, and deferred work such as timers or events. By offloading these tasks to kworker threads, the CPU can continue to perform other operations without being interrupted or slowed down by these background tasks.

Example:
When a process initiates an I/O operation, the kernel receives the request and creates a kernel-level I/O request structure to represent the operation. The kernel then schedules the operation to be executed by a kworker thread.

The kworker thread responsible for handling the I/O operation will then perform the following steps:

- Issue the I/O request: The kworker thread will issue the I/O request to the appropriate device driver or file system module. For example, if the request is to read data from a hard disk, the kworker thread will send the request to the appropriate device driver.

- Wait for the I/O operation to complete: After issuing the I/O request, the kworker thread will wait for the device driver or file system module to complete the operation. During this time, the thread is put in a blocked state, which means it does not consume CPU time and is free to handle other tasks.

- Handle the completion of the I/O operation: When the device driver or file system module completes the I/O operation, it will signal the kworker thread to wake up and handle the completion of the operation. The kworker thread will then update the I/O request structure with the results of the operation and return control to the requesting process.

- Clean up: The kworker thread will clean up any data structures or resources associated with the I/O operation and return to its idle state, ready to handle the next request.

The CMD column in the output of the ps command shows the name of the command that started the process. However, for kernel threads such as kworker, there is no single command that starts the process, so the CMD column displays a process description value instead of real command line.

In the case of kworker, the CMD column will display a value such as [kworker/0:0] or [kworker/u32:3]. 

For example, the entry kworker/2:1H-events_highpri in the ps command output refers to a specific instance of a kworker process. 

/2:1: In this case, 2 indicates that the thread is bound to CPU core 2, and 1 indicates the thread ID.
For workers without CPU affinity the "u" prefix indicates thead pool id instead of cpu core. 

H-events_highpri: This is the name of the workqueue associated with the kworker thread. The "H" prefix indicates that nice value of the pool from which thread (process) was selected is negative.

A workqueue is essentially a list of work items that need to be processed, and each work item represents a task that needs to be executed by the kworker thread.

When a new task is added to a workqueue, the kernel scheduler assigns the task to an available kworker thread that is associated with that workqueue. The kworker thread will then pick up the next task in the workqueue and execute it. Once the task is complete, the kworker thread will go back to the workqueue and pick up the next task in the queue, repeating the process until all tasks in the queue have been completed.

# Chapter 3. Overview of kernel

## Analyzing kernel log

Use `dmesg` command to show kernel logs. Kernel logs and stores the logging message in its internal buffer - ring buffer. This buffer is needed otherwise whatever needs to be logged when the system starts would be lost before logging daemon (rsyslogd).

## Controlling kernel

TODO
https://phuoctaihuynh.wordpress.com/2019/12/05/use-proc-sysrq-trigger-in-linux/#:~:text=SysRq%20or%20%E2%80%9CSystem%20Request%E2%80%9D%20is,%2Fproc%2Fsysrq%2Dtrigger%20.

# Chapter 4. System Files

## /usr/share/applications

This folder contains desktop shortcuts which could be placed on users desktop for quick start of applications.
E.g. to place gnome terminal application shortcut on current user's desktop copy /usr/share/applications/org.gnome.Terminal.desktop to ~/Desktop. 

## ~/.local/share/Trash/files

Contains files and folder in trash bin of current user.


# Chapter 5. Environment Variables

TERM - determines capabilities of currently running terminal emulator, e.g. gnome-terminal. Applications running under terminal use the value to determine which escape sequences can be passed to terminal emulator to display their output. Typical value on Linux based terminal with graphical support is `xterm-256color`.

## Tracking changes in environment variables

TODO