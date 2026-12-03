# Linux

### 1. Foreground vs background processes; hard links vs soft links; finding and

- Foreground process is attached to the terminal. It holds the shell, so I can't run another command until it finishes, and it gets keyboard input and signals like CTRL + C
- Background process runs without holding the terminal, so I get any prompt back right away. I start one by adding `&` at the end of the command.
- "A plain background job still belongs to the terminal session. If I close the SSH session, the shell sends it SIGHUP and it dies. To keep it running I use:

```bash
nohup ./script.sh &, which ignores SIGHUP and writes output to nohup.out
disown, which detaches a job that's already running from the shell
tmux or screen for interactive long-running work
```

- In production, a proper `systemd` service, so it gets restarts, logging and boot-time startup."

```bash
./backup.sh &          # start in background
jobs                   # list background jobs in this shell
fg %1                  # bring job 1 to foreground
Ctrl+Z                 # suspend a foreground process (sends SIGTSTP)
bg %1                  # resume the suspended job in background
Ctrl+C                 # stop a foreground process (sends SIGINT)
```

---

### 2. cleaning up zombie processes.

"A zombie is a process that has finished running, but its parent hasn't read its exit status with the wait() system call yet. It uses no CPU or memory; all that's left is an entry in the process table holding its PID and exit code. It shows as `state Z`

```bash
ps aux # list all process with zobies
ps -eo pid, ppid, stat, cmd | grep -w Z # include the parent PID
top # header line shows the "zombie" count
```

"The key point is that you can't kill a zombie. It's already dead, so `kill -9` on it does nothing. You have to deal with the parent:

- Find the parent: `ps -o ppid= -p <zombie_pid>`
- Ask the parent to reap its children: `kill -s SIGCHLD <ppid>` soft kill signal `SIGTERM`
- If that doesn't work, restart or kill the parent (force kill `SIGKILL`). The zombies are then adopted by `init/systemd` (PID 1), which reaps them automatically.

**_A common follow-up is "What's the difference between a zombie and an orphan process?" Short answer: an orphan is still running but its parent has died, so PID 1 adopts it. A zombie has finished running but its parent hasn't collected its exit status._**

**_A few zombies are harmless. Thousands of them can use up the PID limit, and then the system can't create new processes. In containers this is a common problem: if your app runs as PID 1 and doesn't reap children, zombies pile up._**

---

### 3. Signals and how Linux works, then memory, CPU and disk I/O in depth.

"Linux has two layers. The kernel runs in privileged kernel space and manages hardware, memory, process scheduling and filesystems. User space is where applications run, and they can't touch hardware directly. When an app needs to read a file, open a socket or allocate memory, it asks the kernel through a system call, such as `read(), write(), open() or fork()`.

New processes are created with `fork + exec`. `fork()` makes a copy of the parent process, and exec() replaces that copy with the new program. That's why every process has a parent, and all of them trace back to PID 1 (systemd), which the kernel starts at boot.

"A signal is a software interrupt the kernel delivers to a process to tell it something happened or to ask it to do something. A process can handle a signal in one of three ways:

- Catch it with a custom handler, for example to shut down cleanly
- Ignore it
- Let the default action happen, which is usually to terminate

- `SIGTERM` Polite terminatio request
- `SIGKILL` Force kill, Can't be caught, so no cleanup runs

```bash
kill <pid>                 # sends SIGTERM (15)
kill -9 <pid>              # SIGKILL, last resort
```

---

### 4. CPU, Memory, I/O

For each resource I check _Utilization_, _Saturation_ and _Errors_. My first 60 seconds on a slow box are usually

1. The `top` command is a real-time system monitoring utility in Linux that displays a dynamic view of running processes, CPU load, memory consumption, and system uptime.
2. `uptime`, isplays how long the system has been running, the current time, the number of logged-in users, and system load averages for the past 1, 5, and 15 minutes.
3. `vmstat 1`, reports real-time and historical data on processes, memory, paging, block I/O, interrupts, context switches, and CPU activit
4. `free -h`, displays the total amount of free and used physical and swap memory, as well as the buffers and caches used by the kernel. parses data from `/proc/meminfo`
5. `iostat -xz 1` It monitors system I/O device loading by observing the time devices are active in relation to their average transfer rates, helping administrators balance I/O load between physical disks. ⁠
6. `dmesg -T | tail` used to print or control the kernel ring buffer, which stores diagnostic messages produced by the kernel, device drivers, and hardware events. ⁠ It is essential for troubleshooting hardware issues, driver failures, and boot problems that may not appear in standard system logs.

Linux uses spare RAM as cache on purpose. It keeps recently read file data in the page cache, so low 'free' memory is normal and not a problem."

- **_Swap: disk space used as overflow when RAM runs out. It's very slow compared to RAM._**
- **_RSS (Resident Set Size)_**: the physical RAM a process is actually using. This is the number that matters.
- **_VSZ (Virtual Size)_**: all the virtual memory the process has mapped. It's often huge and usually misleading.
- `du (disk usage)` estimates the space consumed by specific files and directories by walking the directory tree and summing individual file sizes.
- `df (disk free)` provides a high-level overview of the total, used, and available space on mounted file systems

`OOM Killer`: "When RAM and swap both run out, the kernel's OOM killer chooses a process to kill based on its oom_score, which is mostly driven by memory use. I check for it with dmesg -T | grep -i 'killed process' or journalctl -k. I can protect critical processes by setting oom_score_adj to -1000. In containers, hitting the cgroup memory limit kills the container with exit code `137`."

**_`Load` is the average number of processes that are running or waiting to run, and on Linux it also counts processes in D state, which are waiting on disk. A load of 8 on an 8-core machine means it's fully used. A load of 8 on 2 cores means processes are queuing. High load with low CPU usage usually points to an I/O problem, not a CPU problem."_** `mpstat or /proc/cpuinfo`ß

- **Container CPU throttling:** CPU limits are enforced by the CFS scheduler's quota. A container can be slow while host CPU looks fine because it's being throttled.
- **One thing I check for specifically is a single-threaded app holding one core at 100% while overall CPU looks low. mpstat -P ALL shows that immediately."**

DISK I/O: refers to the input and output operations where data is read from or written to storage devices like HDDs, SSDs. ⁠ This process is the primary bottleneck for system performance, occurring when the CPU must wait for storage devices to complete data transfers, resulting in `high %iowait` and system sluggishness. `iostat`

- Writes usually go first into the page cache as dirty pages, and the kernel flushes them to disk later. That's why writes look fast until the cache fills up. Apps that need durability, like databases force the data to disk."
- `IOPS`: Input/Output Operations Per Second, measuring the number of read/write operations completed. This matters for random small I/O, such as databases.
- `Throughput`: The volume of data transferred per second, typically measured in MB/s or GB/s. This matters for large sequential I/O, such as backups and log shipping.
- `Latency`: The time taken for a single I/O operation to complete, measured in milliseconds.
- `Disk Utilization`: The percentage of time the disk is busy processing requests, where values near 100% indicate saturation.

"Disk shows full but du doesn't add up.": "A process still has a deleted file open. A common case is a log file someone deleted with rm while the app was still writing to it. The space isn't freed until the file handle is closed. I find it with `lsof +L1 or lsof | grep` deleted, then restart the process or truncate the file through `/proc/<pid>/fd/<n>`. The right way to clear a live log is `> file.log` or truncate -s 0, `not rm.`"

- `lsof` is for List Open Files and is used to display information about files opened by processes. `lsof +L1` identifies deleted files that are still held open by processes.
- `truncate` is used to shrink or extend the size of a specified file to a given size.

"Disk has free space but I get 'No space left on device'." "The filesystem has run out of inodes, usually because of millions of tiny files such as session files or mail queues. I check with `df -i`

- `df -i` shows the filesystem total inodes available vs used.

Load is high, CPU is mostly idle, and the app is slow."
"High wa, processes in D state and high await in iostat mean a disk bottleneck. Fixes include finding the heavy process with iotop, moving to faster storage (gp3 or io2 on AWS with more provisioned IOPS), adding caching, or tuning the workload."

- High `wa-iowait` indicates that the CPU is idle because it is waiting for storage or network I/O operations to complete.

> I don't wait to SSH in when something breaks. I use `node_exporter`, `Prometheus and Grafana` to alert on things like memory available below 10%, iowait or await rising, load above the core count, and steal time. These commands are what I use to find the root cause once an alert fires."

---

### 5. How do you determine whether a drive is full? and Why may it be full ?

1. **_"I check two things, because a disk can be 'full' in two different ways: it can run out of space (blocks) or out of inodes."_**

```bash
df -h          # space used per mounted filesystem, human-readable
df -i          # inode usage per filesystem
```

2. Next check what's using the space `du` and `sort` based on usage.
3. If `df` and `du` don't agree, check for deleted-but open files. `lsof +L1 or lsof | grep deleted`
4. Find the top level directory that's holding the disk space or lot of inodes and narrow it down.

The drive is full cause is almost always one of these reasons:

1. log files `/var/log/syslog or /var/log/messages` because logrotate is missing or misconfigured.
2. Deleted files still held open The filename is gone, but the inode and the data stay until the process releases them. The fix is to restart the process, or truncate the file through `/proc/<pid>/fd/<fd>`
3. On container hosts, `/var/lib/docker` is usually the culprit: **_old images, stopped containers, unused volumes, build cache, and container logs_**.
4. Inode Exhaustion: "Space is free, but there are millions of small files: PHP session files, mail queues, cache directories, or an app that creates temp files and never deletes them."
5. "`/tmp, /var/tmp`, and package caches like `/var/cache/apt` or `/var/cache/yum`, plus old kernels in `/boot`

> "Services fail in odd ways. Databases can crash or go read-only, apps can't write PID or temp files, SSH logins can fail, and logs stop recording, so you lose visibility exactly when you need it. That's why alerting on disk usage before it gets critical matters so much."

---

### 6. The system is hanging. Diagnose it live; the interviewer reacts to each command's output (df, top, free, dmesg) and asks what you run next.

"Before I touch anything I'd ask a few quick questions:

- What does 'hanging' mean here? Is the app slow, is SSH slow, or is the server completely unreachable?
- When did it start, and was there a _recent deploy_, _config change_ or _traffic spike_?
- Is it one server or all of them?

**_I'd also look at our monitoring dashboards (Grafana) for the last few hours of CPU, memory and disk, because the trend often tells me the answer faster than SSH. Then I'd SSH in. If SSH itself is very slow, that's already a clue that memory or I/O is the problem rather than the application."_**

#### "SSH takes about 20 seconds but you get in. What first?"

- `uptime` to see the load average. (eg:- load is 38 and still rising, since the 1-minute figure ishighter than the 15-min. ), I'll check the number of cores `nproc - 16`. Load on linux counts processes waiting on disk I/O so we can't assume it's CPU yet.
- `top` command to check the **CPU, memory, iowait** usage using `sort`

```bash
%Cpu(s):  3.1 us,  9.4 sy,  0.0 ni,  0.8 id, 85.2 wa,  0.0 hi,  1.5 si,  0.0 st
MiB Mem :  15890.2 total,    142.6 free,  15601.3 used,    146.3 buff/cache
MiB Swap:   4096.0 total,     51.2 free,   4044.8 used.    180.4 avail Mem

  PID USER   PR  NI    VIRT    RES   SHR S  %CPU  %MEM   TIME+ COMMAND
 4021 app    20   0   22.1g  13.8g  21m D   6.2  88.9  412:10 java
   98 root   20   0       0      0    0 R   4.8   0.0   9:44.1 kswapd0
 1187 mysql  20   0    2.9g  410m   9m D   1.1   2.5  88:20.3 mysqld
```

- CPU is not busy: user is 3%. But iowait is 85%, so processes are stuck waiting on I/O.
- Memory is almost gone: only 180 MB available out of 16 GB, and swap is nearly full.
- Memory is almost gone: only 180 MB available out of 16 GB, and swap is nearly full.
- java is using 13.8 GB resident, almost 89% of RAM, and it's in D state, meaning it's waiting on I/O.

| state | meaning                                                                                                                                                         |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `R`   | running - process is currently executing on a CPU                                                                                                               |
| `S`   | INterruptible Sleep - The process is waiting for an event such as I/O operation or a signal.                                                                    |
| `D`   | Uniterruptible Sleep - The process is waiting for I/O resources (like disk or network) and cannot be interrupted or killed by signals until the wait completes. |
| `T`   | Stopped - The process has been paused by a signal `SIGSTOP`                                                                                                     |
| `Z`   | Zombie - The process has finished execution but still has an entry in the process table, waiting for its parent to read its exit status.                        |

So my hypothesis is that this isn't a disk problem in itself. Memory is exhausted, the system is swapping heavily, and the swap traffic is what's causing the iowait. That's called `thrashing`.

use the `free` and `vmstat` commands

```
$ free -h
              total   used   free  shared  buff/cache  available
Mem:           15Gi   15Gi  142Mi    12Mi       146Mi      180Mi
Swap:         4.0Gi  3.9Gi   51Mi

$ vmstat 1 5
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 2 31 4141820 145000  1200 148000 8420 9105 9800  9300 4100 6200  3  9  1 85  0

 # Procs: r (runnable processes) and b (blocked processes waiting for I/O).
 # Memory: swpd (virtual memory used), free (idle memory), buff (buffers), and cache (cache).
 # Swap: si (memory swapped in from disk) and so (memory swapped to disk).
 # IO: bi (blocks received from block device) and bo (blocks sent to block device),
```

| Column      | Problematic Value                                        | What It Means                                                               |
| ----------- | -------------------------------------------------------- | --------------------------------------------------------------------------- |
| **r**       | Sustained **> CPU core count** (e.g. `r=10` on 8 cores)  | CPU saturation — processes are queued waiting for CPU time                  |
| **b**       | Sustained **> 3–5**                                      | I/O bottleneck — processes stuck in uninterruptible sleep waiting on disk   |
| **si / so** | **Any non-zero value** sustained across multiple samples | Active swapping / memory pressure. Both non-zero = swap thrashing           |
| **wa**      | **> 10–20%** sustained                                   | Disk I/O bottleneck — CPU is idle waiting for storage to respond            |
| **st**      | **> 5%** sustained                                       | Hypervisor is stealing CPU from your VM (noisy neighbor / oversubscription) |
| **sy**      | **> 20%** sustained                                      | Excessive kernel overhead (system calls, interrupts)                        |
| **id**      | **Near 0%**                                              | CPU fully saturated (check `us` vs `wa` to determine cause)                 |
| **bi**      | Sustained high reads                                     | Buffer pool too small; app reading from disk repeatedly instead of RAM      |
| **bo**      | Sustained high writes                                    | Write-heavy workload; may be normal for databases but worth watching        |
| **cs**      | Sudden large spikes vs. baseline                         | Context-switch storm — too many threads/processes competing                 |

3. Check the disk `df -h and df -i`. check the disk fullness and the inode count.
4. Check kernel logs `dmesg` to see any `OOM killers`
5. So the root cause is very likely a _memory leak_ or wrong heap sizing in the Java app. It grows until memory runs out, gets OOM-killed, restarts, and grows again. The cycle repeats every few hours.
6. One more point: swap is why it's hanging instead of crashing. **Swap delays the OOM killer**, so instead of the process being killed quickly, the system spends a long time thrashing and becomes unresponsive. That's often worse for users than a fast crash."

`Clarify → check monitoring → form a hypothesis → confirm with data → rule out alternatives → mitigate first → find the root cause → prevent it → postmortem.`

---

### 7. What is in /proc? What can you learn about one process from `/proc/<pid>`?: List running processes without `ps or top`.

"`/proc `is a virtual filesystem. Nothing in it is stored on disk. The kernel generates every file on the fly, in memory, at the moment you read it. That's why most files show a size of 0 bytes but still have content when you cat them.

- System-wide information at the top level: CPU, memory, mounts, network, kernel settings
- A numbered directory for every running process: `/proc/1`, `/proc/4021`

What you can learn about one process from `/proc/<pid>` **_"Almost everything about a process._**

- status
- io
- oom score
- namespaces
- cgroups

`/proc/[0-9]*` matches only the numeric directories, which skips files like `meminfo`.

---

### 8. What is CPU `throttling`? Where do you see it on a host and in a container?

"CPU throttling" can mean two different things, and a strong answer says that up front:

- Hardware throttling. The CPU itself runs slower because it's too hot or hitting a power limit. This is a host-level issue.
- `cgroup` (CFS) throttling. The Linux scheduler pauses a container or service because it used up its CPU limit.

Say a container has a 1 CPU limit and runs 4 threads. When a burst of requests arrives, all 4 threads run in parallel on 4 cores. They use up the 100 ms quota in just 25 ms of real time. Then the container is frozen for the other 75 ms of the period. Over a whole minute, the average might show only 30% CPU. But individual requests get stuck for up to 75 ms, so p99 latency spikes while the dashboards look fine. That's why throttling is one of the most common hidden causes of slow apps in Kubernetes." **_Only the limit causes throttling."_**

`kubectl top and docker stats` don't show throttling at all. They only show usage, which is why throttling so often goes unnoticed. If kube-prometheus-stack is installed, it already includes a `CPUThrottlingHigh` alert."

- Raise the CPU limit, or remove it.
- Scale out instead of up. Use an HPA to add more pods

---

### 9. A script fails with "Too many open files". Fix it, and explain per-process vs system-wide limits.

"In Linux, every open file, socket, pipe or network connection uses a file descriptor (FD). The kernel limits how many FDs can be open at once, and 'Too many open files' means one of those limits was hit."

"My first question is whether the limit is too low, or whether the script is leaking file descriptors. If it's leaking, raising the limit only delays the failure."

- Find the process and count its open FDs

```bash
pgrep -f myscript.sh                       # get the PID
ls /proc/<pid>/fd | wc -l                  # how many FDs are open right now
grep 'Max open files' /proc/<pid>/limits   # its actual limit (soft and hard)
```

- always check `/proc/<pid>/limits`
- Check whether the count keeps growing
- The count rises and never comes down: that's a leak. The script opens files or connections and never closes them. (http clients creating a new session per request instead of reusing one, Database connections opened per query without a connection pool)
- The count is high but stable: the workload really needs that many, for example a busy proxy or database, so the limit is too low. Increase the limit.

---

### 10. A process is in D state and kill -9 does nothing. Why, and what are your options?

`D`state means uninterruptible sleep. The process has made a system call, such as a read or write, and is waiting inside the kernel for an I/O operation to finish, usually from disk, or some other storage.

- In D state the process deliberately doesn't check for signals. The kernel uses this state for operations that must not be interrupted halfway, because stopping a driver or filesystem operation in the middle could corrupt data or leave the kernel in an inconsistent state.
- **_So when I run kill -9, the SIGKILL isn't ignored. It's queued. The process will die the moment the I/O finishes or fails and it comes back out of the kernel. Until then, nothing in user space can touch it, not even root."_**

> "What's the difference between S and D state?" "Both are sleeping. S (interruptible) is waiting for something like network data or a timer, and a signal wakes it up immediately, so kill works. D (uninterruptible) is waiting on I/O the kernel won't interrupt, so signals stay queued until the I/O finishes. Modern kernels also have a killable wait. It shows as D in ps, but it does respond to fatal signals like SIGKILL, and NFS uses it."

---

### 11. Memory is exhausted, ps shows apps using 20%, and dropping the page cache does not help. Where is the memory?

If ps only accounts for 20% and dropping the page cache doesn't help, the memory is being used by something that isn't a process. ps only shows memory that belongs to processes. It doesn't show memory used by the kernel, by `tmpfs`, or by reserved huge pages.

- `ps` shows only process memory. `/proc/meminfo` shows all of it. That's the main point of this question.
- Dropping the cache only frees memory that's also stored on disk. tmpfs and kernel slab have no copy on disk, so they stay.

---

### 12. Find which process keeps writing to a given log file.

1. first check who has the file open `lsof /var/log/app.log` or `ps | grep "app.log"`
2. That works if the process keeps the file open, which most apps and daemons do. If lsof shows nothing, the process probably opens the file, writes, and closes it each time, for example a cron job or a script using `>>`
3. "Once I have the `PID`, `ps -fp <pid>` or `cat /proc/<pid>/cmdline` tells me exactly what it is, and the PPID tells me who started it, such as cron or a systemd service."

---

### 13. Find the process causing heavy disk I/O and throttle it without killing it.

- "First I confirm the disk is actually the bottleneck, then find which process is responsible:"

```bash
iostat
iotop # only processes doing I/O sorted by usage
```

- To pause it briefly, run `kill -STOP <pid>`, then `kill -CONT <pid>` to resume. The process is stopped, not killed.

---

### 14. CPU is at 20% and memory at 40%, yet response time has gone from milliseconds to minutes. How do you investigate, and which layers do you check?

"Low CPU with high latency means the application isn't busy doing work. Requests are stuck waiting on something: disk, network, a lock, a database, another service, or a full thread or connection pool. CPU and memory only tell me the server isn't overloaded with work. They don't tell me where the time is going.

The jump from milliseconds to minutes is also a clue. Something that small going to something that large usually means queueing and timeouts. Requests are waiting in a line, or hitting a timeout and retrying. So I'd look for a resource that's saturated or a dependency that's timing out."

#### Questions to ask:

- All requests or only some endpoints? If only some, I look at what those endpoints depend on, like a specific database query or an external API.
- All instances or one? If it's one, it's a host problem. If it's all of them, it's something shared: the database, the network, or a dependency.
- All users or one region? If it's one region, it points to the network, the CDN, or DNS.
- When did it start, and what changed? A deploy, a config change, a traffic spike, a certificate renewal, infrastructure changes, or a database migration. Most incidents come from a change.

#### Then I check dashboards using the four golden signals:

- **Latency**: look at p99, not just the average. The average hides the slow requests.
- **Traffic**: did request volume change?
- **Errors**: timeouts and **5xx** errors usually rise along with latency.
- **Saturation**: how full are thread pools, connection pools, queues and disks?

> A trace shows exactly which step is slow, for example '58 seconds spent waiting on the DB call'. That can save an hour of guessing."
> Tracing provides a macro-level view of request flows across distributed services to identify where latency occurs.
> profiling offers a micro-level view of internal code execution to reveal why a specific service is slow by analyzing CPU, memory, and stack traces. ⁠

**_I work from the user toward the backend and isolate one layer at a time_**. First try repoducing the user issues.

#### Find the Slow layer from the outside in

Breakdown where the time goes using `curl`

```bash
curl -o /dev/null -s -w \
'dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} first_byte:%{time_starttransfer} total:%{time_total}\n' \
https://api.example.com/health
```

| If this is high | The problem is in                                                                |
| --------------- | -------------------------------------------------------------------------------- |
| `dns`           | DNS resolution                                                                   |
| `connect`       | Network or the load balancer's TCP connection                                    |
| `tls`           | TLS handshake (certificates, CPU used by TLS, OCSP checks)                       |
| `first_byte`    | (with the others small) The application or its backend. It's thinking or waiting |

#### Layer 1: Edge (DNS, CDN, Load Balancer)

- DNS: `dig api.example.com`. Check the query time. A broken resolver causes 5-second timeouts with retries, which adds up quickly.
- Load balancer metrics: healthy host count, target response time, request queue length, 5xx errors. "If half the backends are failing health checks, the rest are overloaded, even though each one's CPU looks fine on average."

#### Layer 2: Network

"Packet loss is a silent latency killer. Lost TCP packets get retransmitted with timeouts that keep increasing, from 200 ms to 400 ms to 800 ms and beyond. A few percent of loss can turn milliseconds into seconds, while CPU and memory look completely normal."

```bash
ss -ti dst <db-ip>                          # per-connection RTT and retransmits
netstat -s | grep -i retrans                # are TCP retransmits rising?
tcpdump
```

#### Layer 3: Host OS

- One hot core: on a 5-core machine, a single-threaded process maxing out one core shows as only 20% overall.
- **Disk latency**: a busy or failing disk, or a cloud disk that's run out of performance credits.
- Steal time: another VM on the same physical host is taking your CPU.
- File descriptor limits: "Too many open files" errors in the logs cause connections to fail and be retried.

```bash
uptime                 # high load with low CPU = processes waiting on I/O (D state)
mpstat -P ALL 1        # 20% average could be ONE core at 100% (a single-threaded bottleneck)
vmstat 1               # wa (iowait), b (blocked processes), si/so (swapping)
iostat -xz 1           # disk await: 2 ms is fine, 500 ms is a problem
top                    # st (steal time) on cloud VMs
dmesg -T | tail        # OOM kills, disk errors, hung tasks
```

#### Layer 4: Application and Runtime

- "Say the app has 200 worker threads, and every one of them is stuck waiting on a slow database call. New requests then wait in a queue for a thread to free up. CPU stays low because the threads are only waiting, but response times reach minutes."

```bash
ss -lnt                 # Recv-Q on a listening socket > 0 = connections waiting to be accepted
```

- "The app has a DB connection pool of, say, 20. If queries become slow, all 20 connections stay busy, and every other request waits for one, sometimes until the pool's timeout of 30 seconds or more. The app logs show something like Timeout waiting for connection from pool."
- "Say a dependency hangs, the call timeout is 30 seconds, and there are 3 retries. That's 90 seconds per request. Worse, retries add more load to a dependency that's already struggling.

#### Layer 5: Dependencies (database, cache, other services)

**_Database (very often the real cause):_**

```sql
-- MySQL
SHOW FULL PROCESSLIST;
SHOW ENGINE INNODB STATUS;     -- lock waits and deadlocks
```

- Slow queries, often from a new deploy, a missing index, or a query plan that changed
- Lock waits: one long transaction or migration blocking everything behind it
- The DB's own connection limit reached
- Replication lag if reads go to replicas
- DB disk I/O or CPU: the DB server may be saturated even though the app server isn't

* "If the cache goes down or gets flushed, every request goes straight to the database. That's a cache stampede, and the DB slows down for everyone."
* External APIs and microservices: "A slow third-party API, such as payments or auth, combined with no timeout or a long timeout makes our app slow too. Tracing shows this immediately."
* Message queues: "If processing is asynchronous, a growing queue backlog means work is completing late even though the API responds."

#### Layer 6: Containers and Kubernetes

```bash
kubectl get pods -o wide                      # restarts, CrashLoopBackOff, pods not Ready
kubectl describe pod <pod>                    # OOMKilled, failed readiness probes
kubectl top pods
kubectl get hpa                               # is it at max replicas?
kubectl get events --sort-by=.lastTimestamp
```

- CPU throttling: the pod is capped by its CPU limit, which shows as low average CPU but high latency (as we covered earlier).
- Failing readiness probes: fewer pods are receiving traffic, so the remaining ones are overloaded.
- The HPA is at its max replicas and can't scale further.
- DNS in Kubernetes: ndots:5 makes each lookup try several search domains first, and conntrack race conditions on UDP cause 5-second DNS delays.
- Service mesh sidecar (Istio/Envoy) problems or misconfigured timeouts.

#### Mitigate while investigating

"Users come first, so I mitigate in parallel with the investigation:

- Roll back the recent deploy or config change if the timing matches. It's the fastest fix.
- Scale out or fail over to healthy instances or another region.
- Capture evidence before restarting: thread dumps, logs and DB process lists. A restart erases the evidence.
- Restart the affected instances to clear stuck threads and pools.
- Kill the blocking DB query or transaction if one is holding locks.

#### Prevention

- Timeouts on every outgoing call, shorter than the user-facing timeout
- Limited retries with exponential backoff and jitter, plus circuit breakers
- Alerts on p99 latency and on saturation (pool usage, queue depth, thread usage), not just CPU and memory
- Distributed tracing and the slow query log turned on
- Canary deploys, so a bad change affects a small share of traffic first
- Load testing to know the system's limits before production finds them

#### Note

1. Low CPU + high latency = waiting, not working. Say this first. It shows you understand the problem.
2. Look at p99, not averages. That applies to CPU, latency and everything else.
3. "What changed?" is always one of the first questions, and a rollback is often the fastest fix.
4. Isolate layers: use curl -w timing, then bypass the LB, then test localhost.
5. The top causes, in rough order: a slow database or locks → exhausted connection or thread pools → slow downstream services with long timeouts and retries → network packet loss or DNS → disk latency → throttling, GC or cloud limits.
6. ms → minutes means queueing and timeouts. Look for whatever is full or timing out.
7. Capture evidence (thread dumps, DB activity) before restarting.
8. Mitigate first, then find the root cause, then prevent it. End with a postmortem.

#### "How do you know whether it's the app or the database?"

"Tracing shows it directly. Without tracing, I check whether the slow endpoints are the ones that use the DB, look at the database's own activity (pg_stat_activity or the processlist) for long-running or blocked queries, and take a thread dump. If threads are waiting on DB calls or on getting a pool connection, it's the database side."

---

### 15 You can't create a file or a directory, but `df` shows free space. What are the possible reasons?

`df -h` only shows block space.

Creating a file needs more than that: **_a free inode, a writable filesystem, the right permissions, and room in the user's quota_**.

- So my first step is to read the exact error message, because it usually points straight at the cause."

- No space left on device ->Out of inodes, usually from millions of small files ->`df -i`. Find and clean the directory with too many files
- Read-only file system -> The filesystem was remounted read-only, often automatically after disk errors
- Permission denied -> Missing write permission on the parent directory, or wrong ownership

---

### 16. What does the load average actually indicate?

"The load average is the average number of processes that want to run over the last 1, 5 and 15 minutes. That covers two kinds of processes:

- Processes running or waiting for a CPU (R state)
- also processes waiting on disk or other I/O (`D` state, `S` uninterruptible sleep state)

```bash
uptime
# load average: 8.20, 6.10, 3.50
nproc
# 4
```

Compare it with the core count:

- Load equal to the core count: fully used, with no queue
- Load below the core count: there's spare capacity
- Load above the core count: processes are waiting in line

"On 4 cores, a load of 8 means that on average, 4 processes are running and another 4 are waiting their turn."

**_The important part: high load doesn't always mean high CPU_**

"Because Linux counts D-state processes, the load can be high while the CPU is idle. So I always check top next:"

| Load | CPU in top         | Meaning                                                       |
| ---- | ------------------ | ------------------------------------------------------------- |
| High | High `us/sy`       | CPU-bound: too much work                                      |
| High | Low CPU, high `wa` | I/O-bound: waiting on disk, NFS or swap                       |
| High | Low CPU, low `wa`  | Processes stuck in `D` state, for example on a hung NFS mount |

Keep in mind

- Load is a count of processes `uptime`, not a percentage. Always compare it with `nproc`.
- Linux includes I/O waits (D state). Most other Unix systems only count CPU. This is the detail interviewers look for.
- Use the 1/5/15-minute figures to tell whether it's rising or falling.
- Load tells you that there's a problem, not what it is. Follow up with `top`, `vmstat 1` and `iostat`.

---

# Troubleshooting

### 1. A production system returns errors after a deployment. Find the root cause, writing commands and hypotheses in a shared doc. `5xx errors after deploy`

"Errors that start right after a deployment make the deployment the main suspect, but I'd confirm that with data instead of assuming it. Since users are affected, I'd roll back first if the timing clearly matches, and find the root cause afterwards.

- Code bug in new version
- Config / env var / secret missing or changed
- DB migration / schema mismatch → new code expects a column that isn't there
- New pods unhealthy (crash, OOM, failing readiness)
- Dependency changed (API contract, library version)

---

### 2. A service's latency doubled while CPU sits at 50%.

"Latency doubling while CPU is only at 50% means one of two things. Either 50% CPU isn't as healthy as it looks, or requests are spending more time waiting on something other than CPU. I'd start by narrowing it down:

- What changed? A deploy, more traffic, or a config change.
- Is it p50 or p99? If only `p99` doubled, some requests are slow. If `p50` doubled, everything got slower.
- All endpoints or only some? If only some, I check what those endpoints depend on."

> p50 latency (the median) is the response time that 50% of requests beat, representing the typical user experience where half the requests are faster and half are slower. ⁠ p99 latency is the value that 99% of requests beat, marking the threshold for the slowest 1% of requests and highlighting tail latency issues like garbage collection pauses or cache misses that averages often hide.

Why 50% CPU can still be the problem ?

- Hyper-threading: 50% can mean every physical core is already busy, since the second logical thread on each core adds little
- One core maxed out while the others are idle (a single-threaded bottleneck)
- Container CPU throttling: average looks fine, but bursts hit the limit
- Averages hide bursts: 50% over a minute can be 100% for a few seconds at a time

**_"Queueing also starts building well before 100%. As utilization rises, waiting time grows faster than load does, so a busy service can double its latency at only 50–70% CPU."_**

If CPU really isn't the cause, find where requests are waiting

- Downstream dependencies: a slower database, cache or API. Check tracing to see which call got slower.
- Cache hit ratio dropped: more requests going to the database.
- Locks or a pool near its limit: DB connection pool or thread pool at 90% full.
- Disk or network: `iostat -xz` 1 await, and TCP retransmits with `netstat -s | grep retrans`.

---

### 3. API calls are slow. What is your approach?

1. Scope it

- All APIs or specific endpoints ? All users or one region ? All instances or one ?
- Since when, and what changed ? A deploy, a config change, more traffic, or an infrastructure change.
- How slow, and which percentile? p50 vs p99, compared with the normal baseline.

2. Check the dashboards (golden signals): Latency, traffic, errors and saturations. **_"If we have tracing, I open a slow trace first. It shows exactly which step is taking the time"_**

3. Isolate the layers

```bash
# curl -w timing is a quick way to show which layer is slow
curl -o /dev/null -s -w 'dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} ttfb:%{time_starttransfer} total:%{time_total}\n' https://api.example.com/endpoint
```

- High `dns/connect/tls`: The problem is DNS, the network or the load balancer.
- High `ttfb (time to first byte)`: The problem is in the app or its backend.
- Then I call the backend directly, skipping the load balancer and finally on localhost, to narrow it further.

4. Check each layer.

| Layer            | What I check                                                                  |
| ---------------- | ----------------------------------------------------------------------------- |
| App              | Logs, error rate, thread pool or connection pool exhaustion, GC pauses        |
| Database         | Slow queries, locks, missing index (pg_stat_activity, slow query log)         |
| Dependencies     | Slow downstream APIs, cache hit ratio, timeouts and retries                   |
| Host / container | CPU per core, throttling, memory and swap, disk await, steal time, slow start |
| Network          | Packet loss, retransmits, DNS delays                                          |

---

### 4. 504s hit the playback service; load balancers and sidecars look healthy but users cannot stream. Triage it.

- `500` Internal Server Error: Indicates an unexpected condition on the application server, often due to bugs, plugin conflicts, or configuration errors.
- `502` Bad Gateway: Occurs when a proxy or gateway receives an invalid response from an upstream server.
- `503` Service Unavailable: Signals that the server is temporarily unable to handle requests, typically due to overload or maintenance.
- `504` Gateway Timeout: Happens when a gateway or proxy does not receive a timely response from an upstream server. ⁠

> Upstream Services: These are providers that supply data or functionality. ⁠ They are less dependent on other services and define the API contracts. ⁠ A failure here affects multiple downstream consumers. ⁠
> Downstream Services: These are consumers that rely on upstream services to function. ⁠ They add value by aggregating or processing data and must handle resilience and fallback mechanisms for upstream failures.

```ini
Client → API Gateway → Order Service → Payment Service → Notification Service
                       (upstream)        (downstream)      (downstream)
```

"A 504 Gateway Timeout means a proxy, such as the load balancer or the sidecar, sent the request upstream and didn't get a reply in time. So the LB and sidecars looking healthy fits the picture. They're working correctly and reporting that something behind them is too slow. The problem is in the playback service itself or something it depends on.

Also, 'healthy' only means the health checks pass. Health checks usually hit a simple /health endpoint that doesn't touch the database, DRM or other dependencies. So pods can look healthy while real playback requests hang."

1. Scope it and check what changed

- All titles, devices and regions, or only some?
- When did it start? Was there a deploy, a config change, or a traffic spike such as a big release or live event?
- If a deploy lines up with the start time, roll back first.

2. Find which hop returns the 504

- "I check the access logs at each hop: CDN, load balancer, ingress, sidecar. The first hop that times out is the one closest to the problem."

3. Bypass the proxies and call the app directly

- "If the app is slow even when called directly, the proxies aren't the problem and the app or its dependencies are."

4. Follow one failing request through its dependencies
   "A playback request usually depends on several services: auth or entitlement, DRM license, manifest generation, metadata DB or cache, and origin storage or CDN. A trace shows which one is slow. If there's no tracing, I check each dependency's latency and errors."

- `504` = the upstream was too slow. The proxy is only reporting it.
- "Healthy" checks can be shallow. Health checks often don't exercise real dependencies.
- Find which hop times out first, then bypass proxies and call the app directly.
- Look at timeouts and retries across layers. Mismatches and retry storms are common in service meshes.
- Mitigate first (rollback, failover, circuit breakers), then find the root cause.

---

### 5. A deploy succeeded and every pod is Running, but users get 503 Service Unavailable. Troubleshoot.

"Running doesn't mean receiving traffic. A pod can be Running while Kubernetes has no backends for the Service, or the traffic can't reach the app's port. A 503 usually means 'no healthy backend to send this to'. So I test each hop, starting at the pod and working outward: `pod → Service → Ingress → load balancer.`"

> Liveness probes determine if a container is alive and healthy; if they fail, Kubernetes restarts the container to recover from deadlocks or unrecoverable errors. ⁠ Readiness probes determine if a pod is ready to serve traffic; if they fail, Kubernetes removes the pod from service endpoints to stop routing traffic, without restarting the container.

1. Are the pod actually Ready ?

```bash
kubectl get pods -l app=web          # READY column: 0/1 means Running but NOT Ready
kubectl describe pod <pod>           # look for "Readiness probe failed"
```

"Only Ready pods are added as Service endpoints. If the readiness probe fails, for example because the deploy changed the health path or port, the Service has zero backends, which returns 503."

2. Does the service have endpoints ?

```bash
kubectl get endpoints web            # empty = the Service sends traffic nowhere
kubectl describe svc web             # check the selector and targetPort
kubectl get pods --show-labels       # do the pod labels match the selector?
```

3. Is the app listening on the right port and address?

4. Test the Service from inside the cluster

5. Check the Ingress and the load balancer
   - The Ingress points to the wrong service name or port.
   - The cloud LB's target group health checks fail often because the health check path changed. An ALB returns 503 when it has no healthy targets.
   - Network policy blocking the service traffic from specific labels.
   - NetworkPolicy blocking traffic from the ingress to the pods.
   - The app itself returns 503, because a dependency is down or it's in maintenance mode. Check the app logs i.e container logs inside the pods.

```bash
kubectl describe ingress web         # correct service name and port? backend errors?
kubectl logs -n ingress-nginx <controller-pod> | grep 503
```

- Running ≠ Ready ≠ in the Service's endpoints`. This is the main point.
- `kubectl get endpoints` is the key command. Empty endpoints explain most 503s.
- The usual causes after a deploy: failing readiness probe → selector or label mismatch → wrong targetPort → app bound to 127.0.0.1 → Ingress or LB health check misconfigured.
- Test hop by hop: `pod → Service → Ingress → LB`.

---

### 6. CPU jumps to 95% after a release. No application errors, no infra changes. Give your step-by-step approach.

"The release is the only change, so the new code is the main suspect. 'No errors' doesn't mean nothing is wrong. It usually means the app is doing more work per request, for example a new loop, heavier logging, a removed cache, or more garbage collection. I'd confirm that, find the hot code, and compare the two versions."

1. Confirm the release is the cause
   - Does the CPU jump line up exactly with the deploy time?
   - Is traffic unchanged? I'd compare requests per second with CPU. If traffic is the same and CPU per request went up, it's the code.
   - Is it on every instance running the new version?

2. Confirm which process is using the CPU and how

```bash
top                  # which process; us (app code) vs sy (kernel/syscalls)
pidstat -u 1         # per-process CPU over time
kubectl top pods     # in Kubernetes
```

- High `us`: the app's own code is doing the work.
- High `sy`: lots of system calls, often from excessive logging or many small writes and network calls.
- Python profiling is the process of analyzing code performance to identify bottlenecks, categorized into deterministic (tracing every call) and statistical (sampling call stacks) methods. ⁠

```python
import cProfile
cProfile.run('foo()')

python -m cProfile myscript.py
```

3. Review what changed in the relese `git diff `

- No errors ≠ no problem. More work per request uses CPU without causing errors.
- Compare CPU with traffic. Same traffic plus higher CPU means the code is the cause.
- Profile before rolling back to keep the evidence.
- `us` vs `sy`, and GC, tell you which kind of CPU work it is.
- The usual culprits: debug logging, a removed cache, inefficient new code, and dependency upgrades.

---

### 7. Explain the complete request flow from a browser to a Kubernetes pod.

"I'd split the journey into two halves:

1. getting to the cluster (DNS, TCP, TLS, load balancer)
2. routing inside the cluster (Ingress, Service, CNI networking, pod)."

> Application Load Balancers (ALB) operate at Layer 7 (the application layer) and route traffic based on content such as HTTP headers, URLs, or cookies, making them ideal for web applications requiring advanced routing. Your traffic is HTTP/HTTPS. You need content-based routing — e.g., /api → one service, /images. You want managed TLS termination. Using containers and need per-request routing.
> Network Load Balancers (NLB) function at Layer 4 (the transport layer), directing traffic based solely on IP addresses and TCP/UDP ports to provide ultra-low latency and high throughput for non-HTTP protocols. Your protocol is non-HTTP (raw TCP, UDP, TLS passthrough). Multiplayer game server using UDP for player state sync or Real-time stock trading engine over custom TCP protocol

```ini
Browser
  │ 1. DNS lookup → IP of the load balancer
  │ 2. TCP handshake + TLS handshake
  ▼
Cloud Load Balancer (ALB / NLB)
  │ 3. forwards to the Ingress controller (via NodePort or straight to pod IPs)
  ▼
Ingress Controller pod (nginx / Traefik / Envoy)
  │ 4. TLS terminated, matches host + path rules → picks a Service
  ▼
Service (ClusterIP)
  │ 5. kube-proxy rules (iptables / IPVS ) pick one READY pod IP
  ▼
CNI network
  │ 6. packet travels to the pod's IP, on the same node or across nodes
  ▼
Pod → (sidecar, if a mesh is used) → container → app
  │ 7. app responds; the reply goes back along the same path
```

| Hop                 | Typical failure                                              |
| ------------------- | ------------------------------------------------------------ |
| DNS                 | Wrong record or NXDOMAIN, stale cache                        |
| TLS                 | Expired or mismatched certificate                            |
| Load balancer       | 502/504, failing target health checks                        |
| Ingress             | 404 (no matching rule), wrong service name or port           |
| Service             | 503 with empty endpoints (selector mismatch, pods not Ready) |
| CNI / NetworkPolicy | Timeouts, traffic blocked between pods                       |
| Pod                 | App errors, wrong port, bound to 127.0.0.1                   |

`DNS → TCP/TLS → LB → Ingress → Service → kube-proxy → CNI → Pod.`

---

### 8. Internal users are fine; external users get 403. Isolate the layer.

- `400` Bad Request: The server cannot process the request due to malformed syntax or invalid input.
- `401` Unauthorized: Authentication is required but has failed or was not provided. ⁠
- `403` Forbidden: The server understands the request but refuses to authorize it, even with valid credentials. ⁠(Authorization)
- `404` Not Found: The requested resource cannot be found on the server.
- `429` Too Many Requests: The client has sent too many requests in a given timeframe, triggering rate limiting.

- 403 = something actively refused the request. A firewall or security group blocking traffic causes a timeout, not a 403. That distinction is a strong point to make.
- The most likely culprits: WAF (Web Application firewall) rules, IP allowlists, and geo-blocking.

---

### 9. One pod shows high CPU but its logs look clean. What next?

"Clean logs only mean nothing is failing. They don't show what the CPU is busy doing. And since it's only one pod, I'd look for what makes this pod different from its siblings: its traffic, its work, its version, or its node."

1. Compare it with the other replicas

```bash
kubectl top pods -l app=api                         # is it really just this one?
kubectl get pods -l app=api -o wide                 # which node is it on?
kubectl get pod <pod> -o jsonpath='{.spec.containers[*].image}'   # same image as the others?
```

- A different image or config: a rollout that didn't finish, or an older or newer version.
- Uneven traffic: check requests per pod in the metrics.

2. Look inside the pod

```bash
kubectl exec -it <pod> -- top            # which process, and which threads
kubectl exec -it <pod> -- ps aux
```

3. Clean logs ≠ idle app. You need a profiler, not logs, to see where CPU goes.
4. Sticky sessions or a hot key: one heavy customer or partition always lands here.
5. Leader election: This pod is the leader and runs the scheduled or background jobs.
6. Stuck background task or loop

---

### 10. Clients report 504 Gateway Timeout. Walk through your debugging.

- `504` (Gateway Timeout) = upstream too slow or unreachable.
- `502` (Bad Gateway)= upstream returned a bad response or closed the connection.
- `503` (Service Unavailable)= no healthy backend available. Knowing these three apart is a strong point

---

### 11. A database connection from a pod fails only for you. Then the DB stops writing logs. Troubleshoot both.

A pod that keeps failing to connect and retrying in a loop can flood the DB logs and fill the disk, and a full disk would explain why the logs stopped."

1. "If it works for everyone else, the database is up. Something about my pod, its network path, or its credentials is different. I start by reading the exact error, because each error points to a different layer."

```bash
kubectl exec -it <my-pod> -- nslookup db.example.internal   # DNS
kubectl exec -it <my-pod> -- nc -zv db.example.internal 5432 # network/port
kubectl exec -it <my-pod> -- psql "host=... user=... dbname=..." # auth
```

| Error                             | Layer           | What to check                                                                                                                                     |
| --------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| could not resolve host            | DNS             | Wrong hostname or env var in my pod, a namespace DNS issue                                                                                        |
| Timeout                           | Network         | `NetworkPolicy` egress in my namespace; the DB security group doesn't allow my node's subnet or pod CIDR; my pod is on a different node or subnet |
| connection refused                | Port / service  | Wrong port, or pointing at the wrong host                                                                                                         |
| password authentication failed    | Credentials     | A stale Secret after a password rotation, the wrong user                                                                                          |
| no pg_hba.conf entry for host     | DB access rules | The DB doesn't allow my source IP                                                                                                                 |
| too many connections for one user | Limits          | A per-user connection limit                                                                                                                       |

2. Comparing with the working pods details.

3. "If logging stopped because the disk is full, the DB may also be about to stop accepting writes, which is a much bigger problem."

4. Check the log disk full `df -h /var/log/postgresql`, `df -i`
5. Log rotation broke it: The file was rotated, but the DB keeps writing to the old, renamed or deleted file.
6. Logs are written but not shipped.

---

### 12. The deploy succeeded but the app returns 404.

"A 404 means the request reached something that couldn't find a matching route. So the network path works. The question is which layer returned the 404: the Ingress or load balancer (no rule matched), or the app (no route matched). I find out who answered first, then work out why it didn't match."

1. Find out who returned the 404

```bach
curl -v https://url
```

- nginx default page, `default backend - 404` then INgress had no matching rule.
- load balancer rule.
- The app's own error formate -. The app is reachable but doesn't have that route.

2. Test the pod directly with the same path

- 404 here too -> Its an app problem.
- works here -> Its the Ingress or routing problem.

3. If its the Ingress

- `kubectle describe ingress app`
- Check if the host matches the domain users actually call.
- Path and `pathType`
- Backend service name and port are correct.

4. DNS or traffic pointing to the wrong place
5. A label collision: The service selector matches another app's pods
6. The CDN cached a 404 from during the deploy -> purge the cache.

---

### 13. A log grows 5 GB a minute and deleting it frees nothing. Recover space without restarting the app.

"Deleting the file only removes its name. The app still has the file open, so the kernel keeps the data on disk until the app closes it. That's why `rm` frees nothing. Instead of deleting, I `truncate` the open file through `/proc`, which frees the space immediately without restarting anything."

```bash
lsof +L1 | grep deleted
# app  4021  appuser  5w  REG  259,1  48318382080  ... /var/log/app.log (deleted)
```

1. Truncate it throught the file descriptor `truncate -s 0 /proc/4021/fd/5` "The space is freed instantly, and the app keeps writing without noticing." confirm with `df /var/log`

---

### 14. `/var` is growing fast. Find the cause.

"First I measure how fast it's growing, then I narrow it down to the directory, then the file, then the process writing it. After that I fix the immediate problem and the root cause."

1. Confirm the growth rate.

```bash
df -h /var
watch -n 10 'df -h /var'
```

2. Find with directory is growing

```bash
du --max-depth=1 /var | sort
```

3. Find the files being written right now

```bash
find /var -type f -size +100M -exec ls -lh # big files changed in the last 5 minutes
lsof =L1 | grep /var # deleted files still using space
```

4. Find which process is writing

```bash
lsof /path/to/file.txt # who has the file opend
```

---

### 15. A Grafana dashboard for a critical business process loads very slowly. How do you restore it?

"Since the dashboard is for a critical business process, I'd restore usability quickly first, then fix the root cause. A slow dashboard is almost always caused by slow queries or an overloaded data source such as Prometheus, Loki or a database, rather than by Grafana itself."

1. scope it

- Is it only this dashboard or all of them? If all, the problem is the data source or Grafana server. If only this one, it's this dashboard's queries.
- Since when? Did someone change the time range, add panels, or did a release add new metrics or labels?

2. Find the slow panels

- "In Grafana I use Inspect → Query on each panel. It shows the query time, number of series and data size. Usually one or two panels cause most of the delay."

3. Slow variable queries-> label_values() scanning all metrics each time the dashboard loads
4. Too many panels or repeated rows -> Dozens of queries fired at once
5. Very frequent auto-refresh -> A 5-second refresh across many viewers hammers the data source
6. Overloaded data source -> Prometheus or Loki short on CPU or memory

---

# Programming

### 1. Bash script to check if the program is running of host and remote servers.

```bash
#!/usr/bin/env bash
# check_app.sh - check whether app.py is running on this host and on remote servers
#
# Usage:
#   ./check_app.sh                      # check this host only
#   ./check_app.sh web1 web2 10.0.1.15  # check this host + remote servers (over SSH)
#   APP=worker.py ./check_app.sh web1   # check a different program
#
# Exit code: 0 if running everywhere, 1 if missing or unreachable anywhere
# (so it can be used from cron, Jenkins or a monitoring check).

APP="${APP:-app.py}"

# "[a]pp.py" trick: the regex matches "app.py" but NOT the literal text "[a]pp.py",
# so pgrep never matches the shell that is running the check itself.
PATTERN="[${APP:0:1}]${APP:1}"
PATTERN="${PATTERN//./\\.}"

failed=0

check_local() {
    local pids
    pids=$(pgrep -f "$PATTERN")
    if [[ -n "$pids" ]]; then
        echo "[OK]   $(hostname): $APP is running (PID: $(echo $pids | tr ' ' ','))"
    else
        echo "[FAIL] $(hostname): $APP is NOT running"
        failed=1
    fi
}

check_remote() {
    local server=$1 output rc
    output=$(ssh -o BatchMode=yes -o ConnectTimeout=5 "$server" "pgrep -f '$PATTERN'" 2>&1)
    rc=$?

    case $rc in
        0)   echo "[OK]   $server: $APP is running (PID: $(echo $output | tr ' ' ','))" ;;
        1)   echo "[FAIL] $server: $APP is NOT running"; failed=1 ;;
        255) echo "[ERR]  $server: SSH failed - $output"; failed=1 ;;
        *)   echo "[ERR]  $server: check failed (exit $rc) - $output"; failed=1 ;;
    esac
}

check_local
for server in "$@"; do
    check_remote "$server"
done

exit $failed
```

### 2. Python Script to read a file with 1000s of hosts and ssh into them and check if a program is running using concurrency, design patterns and OOPS

```python
sem = asyncio.Semaphore(100)

async def check(host):
    async with sem:                                   # at most 100 SSH processes at once
        proc = await asyncio.create_subprocess_exec(
            "ssh", "-o", "BatchMode=yes", host, "pgrep -f '[a]pp\\.py'",
            stdout=asyncio.subprocess.PIPE, stderr=asyncio.subprocess.PIPE)
        await asyncio.wait_for(proc.communicate(), timeout=10)
        return host, proc.returncode == 0

results = await asyncio.gather(*(check(h) for h in hosts))
```

```python
#!/usr/bin/env python3
"""
process_checker_async.py - check whether a program is running on thousands of hosts
over SSH, using asyncio (no threads, no extra libraries).

Usage:
    python3 process_checker_async.py hosts.txt
    python3 process_checker_async.py hosts.txt --program app.py --concurrency 200 --timeout 10
    python3 process_checker_async.py hosts.txt --user deploy --output json > report.json

hosts.txt: one host per line; blank lines and lines starting with # are ignored.
Each line can be "host", "user@host" or "user@host:port".

Exit code: 0 if the program runs on every host, 1 otherwise.

Design:
  - Strategy pattern : CommandRunner (how we reach a host) and Reporter (how we show results)
  - Factory          : create_runner() / create_reporter()
  - Dependency injection: ProcessChecker receives a runner, so it can be tested without SSH
  - Concurrency      : one event loop, one coroutine per host; asyncio.Semaphore caps how many
                       SSH processes run at once; asyncio.wait_for enforces a per-host timeout.
"""

import argparse
import asyncio
import json
import re
import shlex
import sys
import time
from abc import ABC, abstractmethod
from dataclasses import dataclass, asdict, field
from enum import Enum


# ---------- Data model ----------

class Status(str, Enum):
    RUNNING = "RUNNING"
    NOT_RUNNING = "NOT_RUNNING"
    UNREACHABLE = "UNREACHABLE"
    ERROR = "ERROR"


@dataclass(frozen=True)
class Host:
    hostname: str
    user: str | None = None
    port: int = 22

    @classmethod
    def parse(cls, line: str, default_user: str | None = None) -> "Host":
        """Parse 'host', 'user@host' or 'user@host:port'."""
        user = default_user
        if "@" in line:
            user, line = line.split("@", 1)
        port = 22
        if ":" in line:
            line, port_str = line.rsplit(":", 1)
            port = int(port_str)
        return cls(hostname=line, user=user, port=port)

    @property
    def target(self) -> str:
        return f"{self.user}@{self.hostname}" if self.user else self.hostname


@dataclass
class CommandResult:
    returncode: int
    stdout: str
    stderr: str


@dataclass
class CheckResult:
    host: str
    status: Status
    pids: list[int] = field(default_factory=list)
    error: str = ""
    duration_s: float = 0.0


# ---------- Strategy: how we run a command on a host ----------

class CommandRunner(ABC):
    @abstractmethod
    async def run(self, host: Host, command: str, timeout: int) -> CommandResult:
        ...

    @staticmethod
    async def _exec(args: list[str], timeout: int) -> CommandResult:
        """Start a process without blocking the event loop; kill it if it runs too long."""
        proc = await asyncio.create_subprocess_exec(
            *args, stdout=asyncio.subprocess.PIPE, stderr=asyncio.subprocess.PIPE
        )
        try:
            out, err = await asyncio.wait_for(proc.communicate(), timeout=timeout)
        except asyncio.TimeoutError:
            proc.kill()            # don't leave orphaned ssh processes behind
            await proc.wait()
            raise
        return CommandResult(proc.returncode, out.decode(), err.decode())


class SSHRunner(CommandRunner):
    """Uses the system ssh client, so it reuses ~/.ssh/config, keys and ssh-agent."""

    async def run(self, host: Host, command: str, timeout: int) -> CommandResult:
        args = [
            "ssh",
            "-o", "BatchMode=yes",                 # never hang on a password prompt
            "-o", f"ConnectTimeout={timeout}",
            "-o", "StrictHostKeyChecking=accept-new",
            "-p", str(host.port),
            host.target,
            command,
        ]
        return await self._exec(args, timeout + 5)


class LocalRunner(CommandRunner):
    """Runs the command on this machine. Used for testing without SSH."""

    async def run(self, host: Host, command: str, timeout: int) -> CommandResult:
        return await self._exec(["bash", "-c", command], timeout)


def create_runner(kind: str) -> CommandRunner:
    """Factory: choose how hosts are reached."""
    return {"ssh": SSHRunner, "local": LocalRunner}[kind]()


# ---------- Core logic ----------

class ProcessChecker:
    """Checks one host. Knows nothing about SSH details or output format."""

    def __init__(self, runner: CommandRunner, program: str, timeout: int = 10):
        self.runner = runner
        self.timeout = timeout
        # "[a]pp\.py" matches "app.py" but not the literal text "[a]pp\.py",
        # so pgrep doesn't match the remote shell running this check.
        pattern = f"[{program[0]}]{re.escape(program[1:])}"
        self.command = f"pgrep -f {shlex.quote(pattern)}"

    async def check(self, host: Host) -> CheckResult:
        start = time.monotonic()
        elapsed = lambda: round(time.monotonic() - start, 2)
        try:
            result = await self.runner.run(host, self.command, self.timeout)
        except asyncio.TimeoutError:
            return CheckResult(host.target, Status.UNREACHABLE, error="timed out", duration_s=elapsed())
        except OSError as exc:                    # e.g. ssh binary missing, too many open files
            return CheckResult(host.target, Status.ERROR, error=str(exc), duration_s=elapsed())

        if result.returncode == 0:               # pgrep: found
            pids = [int(p) for p in result.stdout.split()]
            return CheckResult(host.target, Status.RUNNING, pids=pids, duration_s=elapsed())
        if result.returncode == 1:               # pgrep: not found
            return CheckResult(host.target, Status.NOT_RUNNING, duration_s=elapsed())
        if result.returncode == 255:             # ssh: connection/auth failure
            return CheckResult(host.target, Status.UNREACHABLE,
                               error=result.stderr.strip(), duration_s=elapsed())
        return CheckResult(host.target, Status.ERROR,
                           error=result.stderr.strip() or f"exit {result.returncode}",
                           duration_s=elapsed())


class FleetChecker:
    """Runs ProcessChecker across many hosts concurrently on one event loop."""

    def __init__(self, checker: ProcessChecker, concurrency: int = 100):
        self.checker = checker
        self.semaphore = asyncio.Semaphore(concurrency)   # cap on simultaneous SSH processes

    async def _check_one(self, host: Host) -> CheckResult:
        async with self.semaphore:
            try:
                return await self.checker.check(host)
            except Exception as exc:              # one bad host must not stop the run
                return CheckResult(host.target, Status.ERROR, error=repr(exc))

    async def run(self, hosts: list[Host], on_result=None) -> list[CheckResult]:
        tasks = [asyncio.create_task(self._check_one(h)) for h in hosts]
        results = []
        for finished in asyncio.as_completed(tasks):   # handle each host as soon as it's done
            result = await finished
            results.append(result)
            if on_result:
                on_result(result)
        return results


# ---------- Strategy: how we report results ----------

class Reporter(ABC):
    def on_result(self, result: CheckResult) -> None:
        """Called as each host finishes (optional live progress)."""

    @abstractmethod
    def summary(self, results: list[CheckResult]) -> None:
        ...


class ConsoleReporter(Reporter):
    def on_result(self, r: CheckResult) -> None:
        detail = f"PIDs {r.pids}" if r.pids else r.error
        print(f"[{r.status.value:<11}] {r.host:<30} {detail}", file=sys.stderr)

    def summary(self, results: list[CheckResult]) -> None:
        counts = {s: 0 for s in Status}
        for r in results:
            counts[r.status] += 1
        print("\n===== SUMMARY =====")
        print(f"Total hosts : {len(results)}")
        for status, n in counts.items():
            print(f"{status.value:<12}: {n}")
        problems = sorted((r for r in results if r.status != Status.RUNNING), key=lambda r: r.host)
        if problems:
            print("\nHosts needing attention:")
            for r in problems:
                print(f"  {r.host:<30} {r.status.value:<11} {r.error}")


class JSONReporter(Reporter):
    def summary(self, results: list[CheckResult]) -> None:
        print(json.dumps([asdict(r) for r in sorted(results, key=lambda r: r.host)], indent=2))


def create_reporter(kind: str) -> Reporter:
    """Factory: choose the output format."""
    return {"console": ConsoleReporter, "json": JSONReporter}[kind]()


# ---------- Entry point ----------

def load_hosts(path: str, default_user: str | None) -> list[Host]:
    hosts, seen = [], set()
    with open(path) as f:
        for line in f:
            line = line.strip()
            if not line or line.startswith("#"):
                continue
            host = Host.parse(line, default_user)
            if host not in seen:                  # skip duplicates
                seen.add(host)
                hosts.append(host)
    return hosts


async def main() -> int:
    parser = argparse.ArgumentParser(description="Check if a program is running on many hosts (asyncio).")
    parser.add_argument("hosts_file")
    parser.add_argument("--program", default="app.py")
    parser.add_argument("--user", help="default SSH user")
    parser.add_argument("--concurrency", type=int, default=100, help="max simultaneous SSH connections")
    parser.add_argument("--timeout", type=int, default=10, help="seconds per host")
    parser.add_argument("--runner", choices=["ssh", "local"], default="ssh")
    parser.add_argument("--output", choices=["console", "json"], default="console")
    args = parser.parse_args()

    hosts = load_hosts(args.hosts_file, args.user)
    checker = ProcessChecker(create_runner(args.runner), args.program, args.timeout)
    reporter = create_reporter(args.output)

    start = time.monotonic()
    results = await FleetChecker(checker, args.concurrency).run(hosts, on_result=reporter.on_result)
    reporter.summary(results)
    print(f"\nChecked {len(hosts)} hosts in {time.monotonic() - start:.1f}s", file=sys.stderr)

    return 0 if all(r.status == Status.RUNNING for r in results) else 1


if __name__ == "__main__":
    sys.exit(asyncio.run(main()))
```

### 3. SQL Query to get top 5 tractions of each customers

```sql
SELECT user_id, transaction_id, amount, created_at
FROM (
    SELECT t.*,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY amount DESC) AS rn
    FROM transactions t
) ranked
WHERE rn <= 5
ORDER BY user_id, amount DESC;
```

---

# CI/CD

### 1. end-to-end pipeline for a Python backend, a React frontend, GitHub Actions and Terraform on GCP.

Every change goes through local hooks → PR checks (CI) → build once → deploy to dev → stage → prod. The same Docker image is promoted through every environment, and Terraform manages all GCP infrastructure. Prod needs a manual approval and goes out as a rolling updates."

```ini
Developer
  │  git commit  → pre-commit hooks (lint, format, secrets)
  │  git push    → pre-push hooks (unit tests)
  ▼
Pull Request to main ──► CI (GitHub Actions)
  lint → unit tests → CodeQL/SAST → dependency + secret scan
  → Docker build → Trivy scan → terraform plan (posted on PR)
  │  review + all checks green
  ▼
Merge to main ──► build & push image (tag = git SHA) to Artifact Registry
  ▼
Deploy DEV   (automatic)       → smoke tests
  ▼
Deploy STAGE (automatic)       → integration / E2E tests
  ▼
Tag v1.4.0 ──► Deploy PROD (manual approval) → canary 10% → 100%
```

CI on every pull request

- Lint and format check: ruff, eslint, prettier, terraform fmt -check, hadolint (for Dockerfiles)
- Unit tests with a coverage gate
- Integration tests against a Postgres service container
- Security scans (next section)
- Docker build and Trivy scan
- terraform plan, posted as a PR comment so reviewers can see what infrastructure will change
- `CodeQL` results show up in GitHub's Security tab.

"Branch protection requires all of these checks to pass and at least one approved review, with CODEOWNERS for sensitive folders like infra/

CD: Deploying to GCP with Terraform

```ini
infra/
  modules/        cloud_run, gcs_frontend, cloud_sql, networking, iam
  envs/
    dev/          main.tf + dev.tfvars      (each env has its own state)
    stage/
    prod/
```

### 2. Model Training CI/CD

Kubernetes Jobs are workload resources designed to run finite, one-off tasks to completion. ⁠ Unlike Deployments or StatefulSets, which manage long-running services, a Job creates one or more Pods and tracks their successful termination, restarting them automatically if they fail until a specified number of completions are reached. ⁠

```ini
Labelling tool ──webhook──► Cloud Run  /webhook
                              │ 1. verify HMAC signature, dedupe event_id
                              │ 2. publish to Pub/Sub, return 202 immediately
                              ▼
                     Pub/Sub topic "dataset-ready"  (+ dead-letter topic)
                              ▼
                      Cloud Run  /process   (push subscription)
                              │ 3. download annotations + images from the tool's API
                              │ 4. convert to YOLO format, write data.yaml + manifest
                              │ 5. upload to gs://datasets/<project>/<version>/   (immutable)
                              │ 6. create a Kubernetes Job on GKE
                              ▼
                 GKE  (GPU node pool, scales from 0)
                   Job: yolo-train-<run_id>
                              │ 7. read dataset from GCS, train, validate
                              │ 8. push metrics to Prometheus, upload checkpoints
                              ▼
               gs://models/<model>/<run_id>/  best.pt, onnx, metrics.json
                              │ 9. register in the model registry; promote if better
                              ▼
                     Slack notification + Grafana dashboard
```

### 3. Prometheus Setup

install the kube-prometheus-stack Helm chart, deployed through ArgoCD so it lives in git. That one chart gives Prometheus, Alertmanager, Grafana, node-exporter, kube-state-metrics and the Prometheus Operator. Then I connect the apps, add alerts and dashboards, and harden it for production."

Self-managed or managed: on GKE, Google Managed Service for Prometheus removes the need to run Prometheus storage yourself

1. Install the stack and edit the `values.yaml`
2. "The app exposes /metrics (in Python, using prometheus_client), and I add a ServiceMonitor.
3. Loki and Promtail or Fluent Bit for logs, if you want logs in Grafana too
4. "Alerts are PrometheusRule resources stored in git. Alertmanager routes them to Slack or PagerDuty, grouped and deduplicated, with routes per team or project."
