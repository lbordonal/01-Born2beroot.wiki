# Mandatory Part
1. **Download Debian image** - [https://www.debian.org/download](https://www.debian.org/download)
2. **New Virtual Machine with Oracle VirtualBox**
    - Name and operating system:
        - Name: Born2beroot
        - Machine Folder: `..nfs/home/<user>/sgoinfre`
        - Type: Linux
        - Debian (64-bit)
    - Memory Size:
        - RAM: 1024MB (recommended)
    - Hard Disk:
        - Create a virtual hard disk now
        - Hard disk file type: VDI (VirtualBox Disk Image)
        - Storage on physical hard disk: Dynamically allocated
        - File location and size: Default location | Size = 30.00GB
    - Mount iso file and Start VM
3. **Debian installation**
    - Install
    - Select language, country, and keyboard
    - Hostname:
        - `<user>42` → `lbordona42`
    - Domain name:
        - Empty and Continue
    - Root password:
        - Choose and note the password
    - Full name for the new user:
        - `<user>` → `lbordona`
    - Password for the new user:
        - Choose and note the password
    - Select timezone
    - Partition disks:
        - Guided - use entire disk and set up encrypted LVM
        - Select the only disk that will appear
        - Separate /home, /var, and /tmp partitions
        - Write the changes to disk and configure LVM? Yes
        - Encryption passphrase: choose and note the password
        - Amount of volume group to use for guided partitioning: The maximum available size is <size>
        - Finish partitioning and write changes to disk
        - Write the changes to disks? Yes
    - Configure the package manager:
        - Scan extra installation media? No
        - Select country
        - Select deb.debian.org
        - HTTP proxy information: Empty and Continue
    - Configuring popularity-contest
        - Participate in the package usage survey? No
    - Software selection
        - Disable all options of software and Continue
    - Install the GRUB boot loader
        - Install the GRUB boot loader to your primary drive: Yes
        - Device for boor loader installation: select `/dev/sda`
    - Installation complete!
4. **Setup sudo, user and group**
- `su` - change to admin user
- `apt install sudo` - sudo installation
- `sudo reboot` - reboot
- `sudo adduser <user>` - add user
    - `sudo adduser lbordona`
- `sudo addgroup <group_name>` - create group
    - `sudo addgroup user42`
- `getent group user42` - view users inside group user42
- `sudo adduser <user> <group>` - add user to group
    - `sudo adduser lbordona user42`
    - `sudo adduser sudo user42`
5. **SSH installation** 
    - `sudo apt update` - refresh repositories
    - `sudo apt install openssh-server` - ssh server installation
    - `sudo service ssh status` - verify ssh status
    - `sudo nano /etc/sshsshd_config` - set parameters
        - *Port 4242* - enable Port 4242
        - *PermitRootLogin no* - disable root access to ssh
    - `sudo nano /etc/ssh/ssh_config` - set parameters
        - *Port 4242* - enable Port 4242
    - `sudo service ssh restart` - restart ssh services
    - `sudo service ssh status` - verify ssh status

6. **SSH Connection**
    - Shutdown VM
    - Oracle VirtualBox:
        - Settings > Network > Advanced > Port Forwarding > New Rule
        - *Host Port = 4242*
        - *Guest Port = 4242*
    - Start VM
    - Open terminal:
        - `ssh <user>@<IP> -p port` - connect to lbordona user in VM - `ssh lbordona@<IP> -p 4242`
        - `ip a` - to discover IP
        - If you are not able to connect with error `kex_exchange_identification: Connection closed by remote host` in terminal, just change connection to Bridge instead of NAT

7. **UFW firewall installation**
    - `sudo apt update` - refresh repositories
    - `sudo apt install ufw` - UFW installation
    - `sudo ufw enable` - enable UFW service
    - `sudo ufw allow 4242` - allow Port 4242 for firewall
    - `sudo ufw status` - check firewall rules and status
8. **Setup sudo password policy**
    - `touch /etc/sudoers.d/sudo_config` - create `sudo_config` file for sudo password config
    - `mkdir /var/log/sudo` - create folder for sudo logs
    - `nano /etc/sudoers.d/sudo_config` - edit the `sudo_config` file with rules:
9. **Setup strong password policy**
    - `nano /etc/login.defs` - change parameters of `login.defs` file
        - *PASS_MAX_DAYS 30* - set password expiration to 30 days
        - *PASS_MIN_DAYS 2* - set minimum days to change password again
        - *PASS_WARN_AGE 7* - set 7 days to warn password expiration date
    - `sudo apt install libpam-pwquality` - installation of `libpam-pwquality`
    - `nano /etc/pam.d/common-password` - modify common password policies
        - `minlen=10 ucredit=-1 dcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root` - insert after `retry=3`
    
    ```c
    minlen=10 //minimum number of characters
    ucredit=-1 //minimum one uppercase character
    dcredit=-1 //minimum one number
    maxrepeat=3 //maximum number of same character repeated
    reject_username //reject username in password
    difok=7 //minimum 7 characters different from the last password
    enforce_for_root //add the rule to root user too
    ```

10.  **Script monitoring.sh**
    - `touch monitoring.sh` in `/home/lbordona/` - create [monitoring.sh](https://github.com/lbordonal/01-Born2beroot/wiki/Born2beroot-Guide#monitoringsh) script
    - `sudo crontab -u root -e` - configure `cron` as root to schedule tasks
        - Select **nano** or **vim**
        - `*/10 * * * * sh /path/to/script` - Set rule to run [monitoring.sh](https://github.com/lbordonal/01-Born2beroot/wiki/Born2beroot-Guide#monitoringsh) → `*/10 * * * * sh /home/lbordona/monitoring.sh`
        - `sudo crontab -u root -l` - check schedule for cron jobs
    
    
11. **BONUS**
    - Verify partitions and setup them correctly
    - **lighttpd**
        - `sudo apt install lighttpd` - install `lighttpd`
        - `dpkg -l | grep lighttpd` - verify `lighttpd` installation
        - `sudo ufw allow 80` - allow port 80 in firewall for `lighttpd`
        - Configuration after WordPress Installation
    - **MariaDB**
        - `sudo apt install mariadb-server` - install MariaDB
        - `dpkg -l | grep mariadb-server` - verify MariaDB installation
        - `sudo mysql_secure_installation` - start script to remove insecure default settings
            - Switch to unix_socket authentication? No
            - Change the root password? No
            - Remove anonymous users? Yes
            - Disallow root login remotely? Yes
            - Remove test database and access to it? Yes
            - Reload privilege tables now? Yes
        - `sudo mariadb` - login to MariaDB console
            - `CREATE DATABASE <database-name>;` → `CREATE DATABASE TestDatabase;` - create new Database
            - `GRANT ALL ON TestDatabase.* TO '<user>'@'localhost' IDENTIFIED BY '<password>' WITH GRANT OPTION;` → ``GRANT ALL ON TestDatabase.* TO '<admin>'@'localhost' IDENTIFIED BY '<admin>' WITH GRANT OPTION;` - new database user and grant them full privileges on the newly-created database
            - `FLUSH PRIVILEGES;` - flush the privileges
            - `exit`
            - `mariadb -u <user> -p` → `mariadb -u admin -p` - login with user and password
            - `SHOW DATABASES;` - to view database created
            - `exit`
    - **PHP**
        - `sudo apt install php-cgi php-mysql` - install `php-cgi` and `php-mysql`
        - `dpkg -l | grep php` - verify `php` installation
    - **WordPress**
        - `sudo apt install wget` - install `wget`
        - `sudo wget [http://wordpress.org/latest.tar.gz](http://wordpress.org/latest.tar.gz) -P /var/www/html` - download WordPress to `/var/www/html`
        - `cd ..` → `cd ..` → `cd /var/www/html`
        - `sudo tar -xvzf /var/www/html/latest.tar.gz` - extract downloaded content
        - `sudo rm /var/www/html/latest.tar.gz` - delete .tar file
        - `sudo cp -r /var/www/html/wordpress/* /var/www/html` - copy content to `/var/www/html`
        - `sudo rm -rf /var/www/html/wordpress` - remove `/var/www/html/wordpress`
        - `sudo cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php` - create WordPress configuration file from its sample
        - 
    - **lighttpd Configuration:**
        - `sudo lighty-enable-mod fastcgi`
        - `sudo lighty-enable-mod fastcgi-php`
        - `sudo service lighttpd force-reload`
    - **FTP - File Transfer Protocol [extra service]**
        - `sudo apt install vsftpd` - install FTP
        - `dpkg -l | grep vsftpd` - verify FTP installation
        - `sudo ufw allow 21` - allow incoming connections using Port 21
        - `sudo nano /etc/vsftpd.conf` - configure FTP
            - uncomment `write_enable=YES`
            - add below lines to set root folder for FTP-connected user:
            
            ```bash
            sudo mkdir /home/<user>/ftp
            sudo mkdir /home/<user>/ftp/files
            sudo chown nobody:nogroup /home/<user>/ftp
            sudo chmod a-w /home/<user>/ftp
            
            user_sub_token=$USER
            local_root=/home/$USER/ftp
            
            ```
            
            - uncomment `chroot_local_user=YES` to prevent user from acessing files or using commands outside the directory tree
            - add below lines to whitelist FTP service:
            
            ```bash
            sudo nano /etc/vsftpd.userlist
            echo <user> | sudo tee -a /etc/vsftpd.userlist
            
            userlist_enable=YES
            userlist_file=/etc/vsftpd.userlist
            userlist_deny=NO
            ```
            
        - Connect to Server via FTP → `ftp <ip>`
    - **LiteSpeed [extra service]**
        - `sudo apt update`
        - `sudo apt upgrade`
        - `wget -O - http://rpms.litespeedtech.com/debian/enable_lst_debian_repo.sh | sudo bash` - add repository for OpenLiteSpeed
        - `sudo apt install **openlitespeed**` - install OpenLiteSpeed
        - `sudo /usr/local/lsws/admin/misc/admpass.sh` - change default password (123456) to your password
            - user: idroot
            - password: your choice
        - `sudo ufw allow 8088/tcp` - allow ports for OpenLiteSpeed
        - `````sudo ufw allow 7080/tcp` - allow ports for OpenLiteSpeed
        - `sudo ufw reload` - restart ufw
        - connect in browser with: IP:7080
    
    ```c
    Defaults  passwd_tries=3 //max number of password tries
    Defaults  badpass_message="Erroooooooooou!!!!!!" //error password message
    Defaults  logfile="/var/log/sudo/sudo_config" //log file
    Defaults  log_input, log_output
    Defaults  iolog_dir="/var/log/sudo/logfile" //log file diretory
    Defaults  requiretty //TTY mode enabled
    Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin" //restrictions paths for sudo
    ```
# monitoring.sh
Your script must always be able to display the following information:

- The architecture of your operating system and its kernel version.

```bash
#Architecture:
arch=$(uname -a)
```

- The number of physical processors.

```bash
#CPU:
cpu=$(nproc)
```

- The number of virtual processors.

```bash
#CPU:
vcpu=$(cat /proc/cpuinfo | grep processor | wc -l)
```

- The current available RAM on your server and its utilization rate as a percentage.

```bash
#RAM:
total_ram=$(free -m | awk '$1 == "Mem:" {print $2}')
used_ram=$(free -m | awk '$1 == "Mem:" {print $3}')
percent_ram=$(free | awk '$1 == "Mem:" {printf("%.2f"), $3/$2*100}')
```

- The current available memory on your server and its utilization rate as a percentage.

```bash
#Disk:
total_disk=$(df -Bg | grep '^/dev/' | grep -v '/boot$' | awk '{td += $2} END {print td}')
used_disk=$(df -Bg | grep '^/dev/' | grep -v '/boot$' | awk '{ud += $3} END {print ud}')
percent_disk=$(df -Bg | grep '^/dev/' | grep -v '/boot$' | awk '{ud += $3} {td+= $2} END {printf("%d"), (ud/td)*100}')
```

- The current utilization rate of your processors as a percentage.

```bash
#CPU:
cpu_usage=$(top -bn1 | grep '^%Cpu' | cut -c 9- | xargs | awk '{printf("%.1f%%"), $1 + $3}')
```

- The date and time of the last reboot.

```bash
#Last boot:
last_boot=$(who -b | awk '{print $3 " " $4}')
```

- Whether LVM is active or not.

```bash
#LVM:
lvm=$(lsblk | grep "lvm" | wc -l)
lvmu=$(if [ $lvm -eq 0 ]; then echo no; else echo yes; fi)
```

- The number of active connections.

```bash
**sudo apt install net-tools**

#Active Connections:
tcp=$(netstat -tunlp | grep tcp | wc -l)
```

- The number of users using the server.

```bash
#Users:
usrs=$(users | wc -w)
```

- The IPv4 address of your server and its MAC (Media Access Control) address.

```bash
#Network:
ip=$(hostname -I)
mac=$(ip a | grep ether | awk '{print $2}')
```

- The number of commands executed with the sudo program

```bash
#Commands:
cmds=$(journalctl_COMM=sudo | grep COMMAND | wc -l)
https
```

## Notes

---

**hostname:**

> **-I:**
Display all network addresses of the host. This option enumerates all 
configured addresses on all network interfaces. The loopback interface 
and IPv6 link-local addresses are omitted.
> 

**uname:**

> -a → print all information
-s → print the kernel name
-v → print the kernel version
> 

**free:**

> -m → display output in MB
> 

**ss:**

> -t → display TCP sockets
-a → all
> 

**netstat:**

> -tu →
-n → show numeric addresses instead of trying to determine symbolic host, port or user names
-l → show only listening sockets
-p → show the PID and name of the program to which each socket belongs
> 

## Embed links


**awk:**

[AWK command in Unix/Linux with examples - GeeksforGeeks](https://www.geeksforgeeks.org/awk-command-unixlinux-examples/)

[awk](https://guialinux.uniriotec.br/awk/)

**wc:**

[wc command in Linux with examples - GeeksforGeeks](https://www.geeksforgeeks.org/wc-command-linux-examples/)

**who:**

[linux last reboot time and date](https://www.cyberciti.biz/tips/linux-last-reboot-time-and-date-find-out.html)

**hostname:**

[uhostnam](https://www.computerhope.com/unix/uhostnam.htm)

**memory:**

[memory](https://www.cyberciti.biz/faq/linux-check-memory-usage/)

**lsblk:**

[Comando lsblk no Linux (listar dispositivos de bloco) [Guia Básico] - Certificação Linux](https://www.certificacaolinux.com.br/comando-linux-lsblk/)

**netstat:**

[Netstat - Sabe com quem a sua máquina está a falar? - Pplware](https://pplware.sapo.pt/tutoriais/netstat-sabe-com-quem-a-sua-maquina-esta-a-falar/)

**grep:**

[Como Usar o Comando Grep no Linux](https://www.hostinger.com.br/tutoriais/comando-grep-linux)

[](https://www.cyberciti.biz/faq/howto-use-grep-command-in-linux-unix/)

**df:**

[How to Check Disk Space in Linux {df and du Commands}](https://phoenixnap.com/kb/linux-check-disk-space)

**cpu:**

[How to Check Number of Processor (vCPU) on Linux VPC - LookLinux](https://www.looklinux.com/check-number-of-processor-vcpu-on-linux-virtual-private-server/)

[](https://www.cyberciti.biz/faq/linux-get-number-of-cpus-core-command/)

**ss:**

[ss(8) - Linux manual page](https://man7.org/linux/man-pages/man8/ss.8.html)

**journalctl:**

[How to Check Sudo History in Linux - Make Tech Easier](http://www.maketecheasier.com/check-sudo-history-linux/)