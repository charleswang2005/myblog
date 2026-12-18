---
draft: false
series: 未分类
title: Linux 系统及应用
date: 2026-09-04T11:51:30+08:00
lastmod: 2026-12-19T00:50:47+08:00
---
# 考核
课堂考勤10%+作业10%+实验报告30%+期末50%
# 第一章 Linux是什么与如何学习
## 选择
1.【单选题】1991 年公开发布 Linux 最初内核版本的是（    ）。

A.Andrew Tanenbaum

B.James Gosling

C.Linus Torvalds

D.Dennis Ritchie

C  
    解析：1991 年由托瓦兹发布，首个版本为 0.02。

2.【单选题】Linux 内核最初的开发工作，是由（    ）完成的。

A.Bjarne Stroustrup

B.Linus Torvalds

C.Dennis Ritchie

D.James Gosling

B  
    解析：最初由托瓦兹一人完成。
## 简答
**3. Linux 内核的主要组成部分及作用**  
进程管理（CPU 调度与资源分配）、内存管理（含虚拟内存与 swap）、文件系统管理（I/O 与文件格式支持）、设备驱动（管理硬件，可编成模块载入）。

**4. Linux 与 UNIX 的关系**  
Linux 参考 POSIX 标准设计，与 UNIX 相容、可共用其软件，故称 Unix Like，并非 UNIX 的分支。

**5. GPL 许可证的核心要求**  
可自由执行、复制、修改、再发行；必须公布源码；修改后仍以 GPL 释出并回馈社群。

**6. Linux 发行版的组成与常见发行版举例**  
Linux 内核、自由软件、工具与文件（Documentations）、可完整安装的程序。
示例发行版：RHEL、Fedora、Ubuntu、Debian、CentOS。
# 第四章 首次登陆与线上求助
## 选择
5.【单选题】在 Ubuntu 桌面里调出终端窗口，默认快捷键是（    ）。

A.Ctrl+Alt+T

B.Alt+Enter

C.Ctrl+Alt+Enter

D.Super+T

A  
    解析：Ubuntu 桌面默认快捷键，本教材以 CentOS 为例，未涉及。

6.【单选题】在 Ubuntu 图形界面中，按（    ）可切换到第 2 个字符终端。

A.Ctrl+Alt+F1

B.Ctrl+Alt+F2

C.Ctrl+Shift+F2

D.Alt+F2

B  
    解析：切换终端用 Ctrl+Alt+F1~F6，F2 即 tty2。

7.【单选题】普通用户登录后，shell 提示符末尾显示的符号是（    ）。

A.$

B.@

C.;

D.!

A  
    解析：一般身份使用者提示字符为 $。

8.【单选题】以 root 身份登录时，命令行提示符末尾才会出现（    ）。

A.#

B.@

C.;

D.!

A  
    解析：root 默认提示字符为 #.

9.【单选题】查看 chmod 命令的完整帮助手册，应执行（    ）。

A.man chmod

B.which chmod

C.type chmod

D.chmod --help

A  
    解析：man 提供完整联机手册；--help 仅简要说明。

10.【单选题】需要离线翻阅命令的联机手册，应使用的命令是（    ）。

A.type

B.man

C.stat

D.file

B  
    解析：man page 为离线联机手册，1、8 为指令，5 为配置文件格式。
## 简答
7. 简述 Linux 命令的一般格式，并说明选项和参数的区别。

`command [-options] parameter1 parameter2 …`。
选项：以 `-`（短选项）或 `--`（完整名称）引导，改变指令的行为；参数：依附在选项之后的处理对象（如文件名、帐号）。

9. 简述 command --help、man、info 三种帮助方式的区别与适用场合。  

`--help`：只列出基本语法与选项，适合快速查已知指令；man：完整联机手册，含 NAME、SYNOPSIS、DESCRIPTION、OPTIONS，数字 1 指令、5 配置文件、8 管理指令；info：把文件拆成 node 并具超链接，适合长篇阅读。
# 第五章 Linux 的文件权限与目录配置
## 选择
23.【单选题】给 data.txt 建一个叫 data_link 的符号链接，正确的是（    ）。

A.ln -s data.txt data_link

B.link -s data.txt data_link

C.ln data.txt data_link

D.cp -s data.txt data_link

A  
    解析：`ln -s 来源文件 目标文件` 才会创建符号链接；如果 `ln` 不加参数，创建的则是实体链接。

24.【单选题】为文件创建软链接，应使用的命令及选项是（    ）。

A.ln -h

B.cp -l

C.ln -s

D.link -s

C  
    解析：`ln -s` 表示符号链接（symbolic link）；如果不加参数，则为 hard link。
## 简答
8. 简述绝对路径和相对路径的区别，并各举一例。

答案：  
绝对路径由根目录 `/` 写起，如 `/var/log/messages`；相对路径不由 `/` 开始，而是相对于目前工作目录，如 `../etc/passwd`。

11. 简述文件的三类用户身份和三种基本权限，并说明读、写、执行权限对目录各表示什么。

三类身份：owner（拥有者）、group（群组）、others（其他人）；三种权限：r、w、x。
对目录：r 读取目录内的文件名清单；w 新建、删除、更名、搬移文件；x 进入该目录成为工作目录。

12. 简述 chmod 的符号法和数字法，并说明 umask 的作用。
  
数字法：r=4、w=2、x=1 累加，如 `chmod 755`。符号法：`chmod u=rwx,go=rx`，身份用 u、g、o、a，操作用 `+`、`-`、`=`，权限用 rwx。  
umask：创建文件或目录时默认要拿掉的权限，文件默认 666、目录默认 777，再减去 umask。
# 第六章 Linux文件与目录管理
## 选择
3.【单选题】显示当前所在目录完整路径的命令是（    ）。

A.ls

B.who

C.pwd

D.cd

C  
    解析：pwd 是 Print Working Directory，显示目前所在目录。

4.【单选题】从 /home/ubuntu 退回上一级目录，应执行（    ）。

A.cd ..

B.cd ~

C.cd -

D.cd /

A  
    解析：`..` 代表上一层目录，`cd ..` 即回上一层。

11.【单选题】能够分页查看文件，并用方向键向前后翻页的命令是（    ）。

A.less

B.tail

C.nl

D.more

A  
    解析：less 可用 [PageUp]、[PageDown] 前往后翻页。

12.【单选题】阅读长文件时，既能分屏又允许回翻的是（    ）。

A.nl

B.less

C.tail

D.more

B  
    解析：more 只能往后翻，less 可前后翻。

13.【单选题】想瞄一眼 /etc/os-release 的头 3 行，应使用（    ）。

A.more /etc/os-release

B.head -n 3 /etc/os-release

C.cat /etc/os-release

D.wc -l /etc/os-release

B  
    解析：head -n 3 取前 3 行。

14.【单选题】查看配置文件前几行内容，合适的命令及选项是（    ）。

A.sort -n 3

B.wc -n 3

C.tail -n 3

D.head -n 3

D  
    解析：head 取前面几行，-n 后接行数。

15.【单选题】想知道 /etc/passwd 有多少行、多少词、多少字节，应使用（    ）。

A.nl /etc/passwd

B.stat /etc/passwd

C.wc /etc/passwd

D.od -c /etc/passwd

C  
    解析：wc 统计行数、词数、字节数。

16.【单选题】一次输出某文件的行数、单词数和字节数，使用的命令是（    ）。

A.ls -l /etc/passwd

B.file /etc/passwd

C.wc /etc/passwd

D.grep -c /etc/passwd

C  
    解析：同上，wc 一次输出行数、单词数、字节数。
## 简答
10. 简述标准输入、标准输出、标准错误的重定向符号，并说明管道的作用。

答案：  
标准输入 `<`，标准输出 `>`（覆盖）、`>>`（累加），标准错误 `2>`。  
管道 `|`：前一指令的输出交给后一指令当输入，不显示在屏幕上。
# 第七章 Linux 磁盘与文件系统管理
## 选择
35.【单选题】以树形结构列出磁盘及分区信息，应使用（    ）。

A.blkid

B.mount

C.sfdisk -l

D.lsblk

D  
    解析：lsblk 是“list block device”的缩写，能列出系统所有磁盘及其分区数据，输出时以树状（`|-`、`` `- ``）呈现。

36.【单选题】查看块设备的树形结构，合适的命令是（    ）。

A.blkid

B.lsblk

C.mount

D.fdisk -l

B  
    解析：lsblk 默认按树形结构列出块设备；blkid 只列 UUID 与文件系统类型，fdisk -l 不呈树形结构。

37.【单选题】对已卸载的 /dev/sdb1 做一致性检查并修复，应执行（    ）。

A.tune2fs -l /dev/sdb1

B.fsck /dev/sdb1

C.badblocks /dev/sdb1

D.dumpe2fs /dev/sdb1

 B  
    解析：对已卸载的设备做一致性检查与修复用 fsck（ext4 用 fsck.ext4，XFS 用 xfs_repair）；tune2fs -l、dumpe2fs 只能查看信息，badblocks 只用于检测坏轨。

38.【单选题】文件系统出问题需要检查修复时，用（    ）。

A.df

B.fsck

C.mkfs

D.du

B  
    解析：文件系统出错要检查修复，用 fsck；检查时必须处于卸载状态，否则可能危害系统。
## 简答
13. 简述硬链接与软链接的区别（至少写出 3 点）。

答案：  
① 硬链接与源文件共用同一 inode；软链接是独立新文件，有独立 inode。  
② 删除源文件后，硬链接仍可读取；软链接失效。  
③ 硬链接不能跨文件系统、不能链接目录；软链接两者皆可。  
④ 硬链接不额外占 inode 与 block，软链接会占用。
# 第八章 文件的压缩、打包与备份
25.【单选题】把 data.tar.gz 解压到当前目录，应执行（    ）。

A.tar -jcvf data.tar.gz

B.tar -tvf data.tar.gz

C.gunzip data.tar.gz

D.tar -zxvf data.tar.gz

D  
    解析：解开文件用 `-x`；`-z` 表示通过 gzip 支持进行解压缩；`-v` 显示正在处理的文件名；`-f` 后接文件名。

26.【单选题】解压 .tar.gz 归档时，tar 的正确选项是（    ）。

A.-czvf

B.-xzvf

C.-tzvf

D.-rvf

B  
    解析：`-c`、`-t`、`-x` 不能同时出现：其中 `-c` 用于创建，`-t` 用于查看，`-x` 用于解开；`.tar.gz` 对应 `-z`，因此解压缩时用 `-xzvf`；`-C` 可指定解压目录。

# 第十一章 正则表达式与文件格式化处理
17.【单选题】在 /var/log/syslog 中忽略大小写查找 error，应执行（    ）。

A.grep -x error /var/log/syslog

B.grep -i error /var/log/syslog

C.grep -w error /var/log/syslog

D.grep -q error /var/log/syslog

B  
    解析：grep -i 表示忽略大小写的差异。

18.【单选题】grep 要忽略大小写，应加上的选项是（    ）。

A.-v

B.-i

C.-n

D.-c

B  
    解析：-i 表示忽略大小写。
# 第十三章 Linux 帐号管理与 ACL 权限设置
## 选择
29.【单选题】创建用户 stu 并同时创建其主目录，应执行（    ）。

A.useradd -M stu

B.useradd -s stu

C.useradd -d stu

D.useradd -m stu

D  
    解析：useradd 加 -m 才会自动建立主文件夹。

30.【单选题】用 useradd 建账号时，想把主目录一起建出来，要加上的选项是（    ）。

A.-d

B.-g

C.-m

D.-r

C  
    解析：-m 表示创建主文件夹；-d 指定路径、-g 指定初始群组、-r 表示系统帐号。

31.【单选题】为已有用户 stu 设置登录口令，应执行（    ）。

A.passwd -S stu

B.usermod -p stu

C.chpasswd stu

D.passwd stu

D  
    解析：passwd stu 为指定帐号设置或修改登录口令。

32.【单选题】给用户设置或修改登录口令，用（    ）。

A.chage

B.usermod

C.passwd

D.gpasswd

C  
    解析：passwd 用于设置或修改登录口令；chage 管理口令时效。

33.【单选题】删除用户 stu，并同时删除其主目录，应使用（    ）。

A.userdel -f stu

B.delgroup stu

C.userdel -d stu

D.userdel -r stu

D  
    解析：userdel 加 -r 会连带删除主文件夹。

34.【单选题】用 userdel 删账号时，想连带删掉主目录，要加上的选项是（    ）。

A.-f

B.-m

C.-r

D.-d

C  
    解析：-r 为删除主文件夹；-f 为强制删除。
## 简答
14. 简述 /etc/passwd、/etc/shadow、/etc/group 三个文件的作用。

答案：  
`/etc/passwd`：记录帐号基本信息（帐号、UID、GID、家目录、shell）。  
`/etc/shadow`：记录密码及时效。  
`/etc/group`：记录群组名称、GID 与成员
# 第十六章 程序管理与 SELinux 初探
19.【单选题】要列出系统全部进程及各自的 CPU、内存占用，应使用（    ）。

A.vmstat 1

B.ps aux

C.pstree

D.pgrep -a

B  
    解析：ps aux 可观察系统中所有进程（含后台执行），并显示其 CPU、内存占用。

20.【单选题】查看所有运行中进程的详细状态，较合适的命令是（    ）。

A.mount

B.free

C.ps aux

D.jobs

C  
    解析：同第 19 题；jobs 只能查看当前 shell 的后台工作。

21.【单选题】让 report.txt 归 zhangsan 所有，应执行（    ）。

A.chattr zhangsan report.txt

B.passwd zhangsan

C.chown zhangsan report.txt

D.chroot zhangsan report.txt

C  
    解析：chown 用于改变文件拥有者，合成语法为 `chown 帐号名称 文件或目录`。

22.【单选题】把文件 /data/a.txt 的属主改成 ops，应执行（    ）。

A.chmod ops /data/a.txt

B.chgrp ops /data/a.txt

C.chown ops /data/a.txt

D.usermod ops /data/a.txt

C  
    解析：chown 用于改变所属的拥有者；改变群组用 chgrp，改变权限用 chmod。
# 第十七章 认识系统服务 / 网络端口
39.【单选题】哪条命令能列出本机 TCP 监听端口及占用它的进程（    ）。

A.ss -ua

B.ss -tan

C.ss -s

D.sudo ss -tlnp

39. D  
    解析：ss 的各个选项是：`-t` 表示 TCP，`-l` 表示监听中，`-n` 表示不解析端口名称，`-p` 表示显示占用进程；同时使用 `-tlnp` 即可列出本机正在监听的 TCP 端口，以及占用这些端口的进程。

40.【单选题】本机有哪些端口在监听、被哪个进程占用，用（    ）查看。

A.netstat -r

B.ss -tlnp

C.ping

D.ss -s

B  
    解析：`ss -tlnp` 用于列出正在监听的端口，以及占用这些端口的进程；其中 `-l` 表示 listening。
# 其他
## 选择
27.【单选题】要有安全加密地登到 192.168.1.100 这台机器上，应使用（    ）。

A.rcp 192.168.1.100

B.scp 192.168.1.100

C.sftp 192.168.1.100

D.ssh 192.168.1.100

答案：Q

难度：Q

解析：Q

知识点：Q

D  
    解析：ssh 用于加密远程登录，rcp、scp、sftp 用于文件传输；本教材基础学习篇没有 SSH 章节，相关内容属于服务器架设篇。

28.【单选题】远程登录 192.168.1.100，要求传输加密，应使用（    ）。

A.ssh

B.rlogin

C.rsh

D.ftp

A  
    解析：ssh 即是要求传输加密的远程登录方式，而 rlogin、rsh、ftp 都以明文传输。

41.【单选题】网站启用 HTTPS 后，默认对外服务的端口号是（    ）。

A.110

B.3306

C.8080

D.443

D  
    解析：教材中没有 HTTPS 默认端口的说明，资料库未覆盖，443 属于常识范畴。

42.【单选题】下列端口号中，HTTPS 协议默认使用的是（    ）。

A.8081

B.9443

C.443

D.8443

C  
    解析：同上，HTTPS 默认使用 443。

43.【单选题】与微内核相比，Linux 内核的架构特点是（    ）。

A.内核功能集中，各模块运行在同一地址空间

B.Solaris

C.FreeBSD

D.Minix

A  
    解析：本教材第一章只讲了 Linux 与 Minix 的发展经过，没有对比两者的内核架构；按常识，Linux 采用宏内核，各功能模块集中在同一地址空间运行。

44.【单选题】与 Minix 采用的微内核不同，Linux 使用的是（    ）结构。

A.宏内核

B.用消息传递实现服务

C.只提供最基本的调度

D.把文件系统放到用户态

A  
    解析：Minix 采用微内核，Linux 采用宏内核。
## 编程
 1. (简答题) 请按下列要求完成定时任务：
 （1）以 root 身份编辑 root 的定时任务列表。
 （2）每月 1 日凌晨 0:30 把 /var/log 打包备份到 /backup，文件名含年月。
 （3）每周日 23:00 执行脚本 /root/clean.sh。
 （4）每小时的第 20 分钟统计根分区使用率并追加到 /var/log/disk____usage.log。
 （5）删除当前用户的全部定时任务，并说明还原办法。
 
答案：  
（1）`sudo crontab -e`（root 身份）。  
（2）`30 0 1 * * tar -zcf /backup/log_$(date +\%Y\%m).tar.gz /var/log`  
（3）`0 23 * * 0 /root/clean.sh`  
（4）`20 * * * * df -h / >> /var/log/disk_usage.log`  
（5）`crontab -r`；还原：事前 `crontab -l > cron.bak` 备份，事后 `crontab cron.bak` 导回。  
依据：定时任务使用者的设置方式为 `crontab [-u user] [-l|-e|-r]`，全部用户的任务都记录在自己的 crontab 中。

 2. (简答题) 请按下列要求完成定时任务：
 （1）用 crontab -e 进入当前用户的定时任务编辑界面。
 （2）每个工作日 8:00 和 18:00 各执行一次脚本 /home/ubuntu/backup.sh。
 （3）每 30 分钟检查 /var/log/auth.log 中的失败登录并追加到 /var/log/login____fail.log。（4）每天 2:00 清理 /tmp 下 7 天未修改的文件。
 （5）查看定时任务服务状态，并说明未生效时的排查步骤。

（1）`crontab -e`  
（2）`0 8,18 * * 1-5 /home/ubuntu/backup.sh`  
（3）`*/30 * * * * grep -i failed /var/log/auth.log >> /var/log/login_fail.log`  
（4）`0 2 * * * find /tmp -mtime +7 -exec rm -f {} \;`  
（5）`systemctl status crond`；排查：先确认服务是否启动，再检查时间字段、命令是否使用绝对路径、`/etc/cron.allow` 与 `/etc/cron.deny` 是否限制该用户，最后看 `/var/log/cron`。  
依据：`find -mtime +n` 表示 n 天之前（不含 n 天本身）被更动过的文件
