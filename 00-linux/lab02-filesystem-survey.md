# LAB-02 — Filesystem Survey

## Objective
To identify where the package manager of a Linux workstation stores its important system resouces, specifically the following:

- Executable
- Configuration
- Persistent State
- Logs

## Environment
| Specification | Value |
| :--- | :--- |
| **OS** | Linux (ArchLinux distribution)
| **Shell** | Bash
| **Investigated Application** | Pacman package manager
| **Date** | 2026-12-03 |


## Investigation

### Executable

The executable path was found using:
```
command -v pacman
```

Output:
```
/usr/sbin/pacman
```

To verify that the received executable path output is associated with pacman, the following command was executed:
```
type pacman
```

Output:
```
pacman is /usr/sbin/pacman
```

#### Findings
The executable path was found to be `/usr/sbin/pacman` through `command -v` and verified using `type`.

#### Technical Reasoning
Following the FHS, executable paths are commonly located on /usr/bin, /usr/local/bin, /usr/sbin where in this case we have confirmed that the executable path lived on /usr/sbin. `command -v` allowed us to see what path the shell resolves without executing the command. Verified this using 'type' which allows us to see how the shell interprets the command.

### Configuration
Following the convention on system wide configuration location, the search was executed on `/etc` then piped its stdout to `grep` to filter out unneeded information :
```
ls -la /etc | grep pacman
```

Output:
```
drwxr-xr-x    - root 11 Jun 10:40 pacman.d
.rw-r--r-- 2.9k root 23 Aug 19:49 pacman.conf
```

The result showed two results:
- a pacman directory
- a pacman file with conf as file extension

*Note: to distinguish a file from a directory, we refer to the permission line where directories would have 'd' on the first character*

From the results, we can infer that the `pacman.conf` is the pacman configuration file. To verify this, we are going to print the content of `pacman.conf` file using:
```
cat /etc/pacman.conf
```

*The lab instructions explicitly states to avoid copying entire system configuration files so the output will not be shown.*

The manual file content inspection confirmed it is the configuration file for pacman based on observed indicators:
- Usual notes from the developer at the top starting with #
- File configuration format that has everything to do with pacman settings

#### Findings
The configuration file was found to be `/etc/pacman.conf` and was verified through manual file content inspection.

#### Technical Reasoning
Following the FHS, system-wide configuration files are usually placed on /etc which allowed for easy pathfinding.

### Persistent State
Following the standard location for persistent state information, the search was executed on `/var/lib` directory then the stdout was piped to `grep` to filter for clues on pacman using:
```
ls -la /var/lib | grep pacman
```

Output:
```
drwxr-xr-x 1 root   root     18 Dec  3 15:16 pacman
```

The output showed one directory result for pacman search. To confirm, a directory content inspection was done using:
```
ls -la /var/lib/pacman
```

Output:
```
drwxr-xr-x 1 root root    18 Dec  3 15:16 .
drwxr-xr-x 1 root root   432 Oct 15 01:26 ..
drwxr-xr-x 1 root root 59100 Dec  3 15:16 local
drwxr-xr-x 1 root root   142 Dec  3 15:16 sync
```

The output of this search showed a directory named local which should be pacman's local package database. To confirm, a manual directory content was done using:
```
ls -la /var/lib/pacman/local
```

*Note due to the output containing so much information on installed packages it will not be displayed here*

Additional verification was done using:
```
pacman-conf
```

*The output showed many information unnecessary to this lab so it will not be pasted here in full*

One important snippet on the output is:
```
DBPath = /var/lib/pacman/
```

The result for the manual inspection and utilizing effectie configuration confirmed that it is indeed the local package database of pacman as the data it contains include the packages installed by pacman.



##### Findings
The persistent state path is `/var/lib/pacman`

#### Technical Reasoning
Following FHS, persistent state information is usually located on /var/lib away from its configuration and logs. The usage of effective configuration cmd for pacman which is `pacman-conf` is incredibly helpful on verification as it contains all configuration information which includes but not limited to the DBPath.

### Logs
Following the standard placement for log locations, the search was done on `/var/log` then we pipe the stdout to `grep` to filter out to only get what we want using:
```
ls -la /var/log | grep pacman
```

Output:
```
-rw-r--r--  1 root root             916059 Dec  3 15:16 pacman.log
```

The result showed one file which matches the file being searched, then to confirm a manual inspection is done using:
```
cat /var/log/pacman.log
```

*The lab instructions explicitly states to avoid copying log file contents so the output will not be shown.*

The following are the observed indicators which allows us to confirm this:
- file name match
- log output showing everything about pacman events

Additional verification was done with effective configuration using:
```
pacman-conf
```
*Just like the earlier run of this command on Persistent State, the output showed many information unnecessary to this lab so it will not be pasted here in full*

One snippet from the output shows:
```
LogFile = /var/log/pacman.log
```

That goes to show that the log file path of pacman shown earlier is confirmed to be true. 


#### Findings
The pacman log file is found to be `/var/log/pacman.log`

#### Technical Reasoning
The pacman log was easily found following FHS on usual log locations which is on `/var/log`. From the earlier run of the effective configuration command for pacman using `pacman-conf` included but not limited to the result of LogFile path.

## Summary of Findings
| Resource | Verified Location | Purpose |
| :--- | :--- | :--- | 
| Executable | /usr/sbin/pacman | The executable path the shell resolves to run pacman |
| Configuration | /etc/pacman.conf | The configuration file that keeps pacman settings to modify pacman behavior
| Persistent State | /var/lib/pacman | The directory that contains local pacman package database
| Logs | /var/log/pacman.log | The log file that contains the events on pacman program

## Conclusion
Like most programs, Pacman package manager follows FHS to structure its resources, effectively making it easier for system administrators and programs to find also as a way for separation of concerns.

## References
- Type manual page
- Command manual page
- Pacman manual page
- MD syntax consultation: https://www.markdownguide.org/basic-syntax/
- TCM provided lab report sample: references/docs/lab-report/csv-order-validation-test.md