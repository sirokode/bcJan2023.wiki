Housekeeping commands
* **df -h** How much disk space?
* **lscpu** How much CPU?
* **free –m**​ free memory
* **uptime** how long been up
* **top** what are top most resources users?
* **uname** #list info about OS
* **cat /etc/os-release**
* * cat /etc/lsb-release

### Running
* **ps**
* **jobs**
* * > list jobs on the server. These only available in shells: csh, bash, tcsh, and ksh
* **jobs -n**
* * > list jobs whose status has changed since last notification


### Networking
* **hostname**

### check if a given process is running
* **ps**
**  **ps -ef | grep** <the process>
* **kill -9 <process-id>**
* **diff**
* * diff -c

### File  management
* **chmod ugo**
**  chmod 0777**
**  chmod Can use `+ or -, w, r x`
* chown user:group

### execute bash script or shell commands
* **./<script name>**

### Install applications
* **apt update** First update system
* * sometimes it may be `apt get update`
* **apt install** <name of app> then install, consult developer info for how to
* **Remove** application May be involved, 
**  Application write to many places
**  Uninstall may not completely remove all, 
**  **Always** check with OS or app developer how to
