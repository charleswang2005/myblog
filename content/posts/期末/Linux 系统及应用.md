---
draft: false
series: 未分类
title: Linux 系统及应用
date: 2026-09-04T11:51:30+08:00
lastmod: 2026-12-15T11:27:19+08:00
---
# 考核
课堂考勤10%+作业10%+实验报告30%+期末50%
# 1 Linux基础与命令帮助
## 练习题
**1. Linux内核最初由谁开发？**  
Linus Torvalds。

**2. Linux 操作系统内核的最初开发者是谁？**  
Linus Torvalds。

**3. GNU/Linux中的Linux通常指什么？**  
Linux内核；发行版还包含大量用户空间工具。

**4. 举出两种Linux发行版。**  
Ubuntu、Debian（或CentOS、Fedora）。

**5. Ubuntu桌面环境打开终端的默认快捷键？**  
Ctrl+Alt+T。

**6. Ubuntu属于哪个发行版系列？**  
Debian系列。

**7. Linux常见的四个特性是什么？**  
多用户、多任务、开源、网络功能丰富。

**8. 普通用户登录后命令行提示符通常是什么？**  
$。

**9. 何为Shell？**  
用户与操作系统交互的命令解释器，如Bash。

**10. Ubuntu默认快捷键如何打开终端？**  
Ctrl+Alt+T，可自定义。

**11. 查看cp命令详细帮助手册用什么命令？**  
man cp。

**12. Bash普通用户常见提示符结尾？**  
$；root为#。

**13. 如何查看当前工作目录？**  
pwd。

**14. Linux命令和文件名区分大小写。（ ）**  
对。

**15. 如何进入用户主目录？**  
cd 或 cd ~。

**16. 如何返回上一级目录？**  
cd ..。

**17. GPL软件可修改并销售，修改后仍须开放源代码。（ ）**  
正确。

**18. 如何查看cp的手册？**  
man cp。

**19. 查看Bash内建命令cd的帮助？**  
help cd。

**20. 只有一个根目录“/”，其他目录都挂在根目录下。（ ）**  
对。

**21. 判断命令是内建还是外部程序？**  
type 命令名。

**22. Linux普通文本文件名查找一定区分大小写吗？**  
对，默认区分。

**23. 简述Linux主要特性（至少4点）。**  
多用户、多任务、开源、支持多种硬件平台、支持网络及权限管理。

**24. GPL软件修改可私下使用不发布吗？**  
可以；分发时须遵守许可证条款。

**25. Linux内核主要体系结构？**  
宏内核（单内核），支持可加载内核模块LKM。

**26. Linux在多用户多任务方面的定位？**  
典型多用户、多任务操作系统。

**27. Ubuntu属于哪个发行版系列？**  
Debian系列。

**28. sudo命令主要作用？**  
在/etc/sudoers授权下以其他用户（默认root）执行单条命令。

**29. Shell中文件名含空格如何处理？**  
用引号包裹或反斜杠转义。

**30. Linux内核由Linus Torvalds于1991年发布。（ ）**  
对。

**31. Shell空格用于分词，含空格文件名须引用或转义。（ ）**  
对。

**32. Linux与Windows主要区别（至少4点）。**  
①Linux开源、Windows专有；
②Linux多发行版、Windows统一发行；
③Linux用/根目录树、Windows用盘符；
④Linux默认区分大小写、Windows默认不区分。
# 2 文件浏览与文本处理
## 练习题
**1. 如何长格式列出当前目录文件？**  
ls -l。

**2. 既能分页显示文件内容，又允许方向键前后翻页浏览的命令？**  
less 文件名。

**3. 如何同时显示隐藏文件？**  
ls -la。

**4. 如何创建多层目录？**  
mkdir -p 目录路径。

**5. 显示/etc/os-release开头3行内容的命令？**  
head -n 3 /etc/os-release。

**6. 如何建立空文件？**  
touch 文件名。

**7. 如何查看完整文本？**  
cat 文件名。

**8. 统计/etc/passwd的行数、单词数和字节数？**  
wc /etc/passwd。

**9. 如何分页并前后滚动查看文件？**  
less 文件名。

**10. 如何查看文件前3行？**  
head -n 3 文件名。

**11. 在/var/log/syslog中查找error并忽略大小写？**  
grep -i error /var/log/syslog。

**12. 如何查看文件末尾10行？**  
tail -n 10 文件名。

**13. 如何持续查看日志追加内容？**  
tail -f 日志文件名。

**14. 如何统计文本行数？**  
wc -l 文件名。

**15. 如何同时统计行、词、字节？**  
wc 文件名。

**16. 查看文件含error的行且忽略大小写？**  
grep -i error 文件名。

**17. 如何给匹配的原文件行添加行号？**  
cat -n 文件名 | grep 匹配串。

**18. 如何统计匹配的行数？**  
grep -c 匹配串 文件名。

**19. 如何显示不含error的行？**  
grep -v error 文件名。

**20. 如何输出指定文本第二行？**  
head -n 2 文件名 | tail -n 1。

**21. 按冒号提取/etc/passwd第1和第3字段？**  
cut -d: -f1,3 /etc/passwd。

**22. 如何按行排序并去重？**  
sort -u 文件名。

**23. 将一行内容覆盖写入文件的命令？**  
echo "内容" > 文件名。

**24. 将内容追加到文件末尾的命令？**  
echo "内容" >> 文件名。

**25. 如何统计所有出现次数而不是匹配行数？**  
grep -o '字符串' 文件名 | wc -l。

**26. tail默认显示文件末尾多少行？**  
10行。

**27. 对a.txt按行排序输出？**  
sort a.txt。

**28. 以冒号为分隔符输出/etc/passwd每行第1字段？**  
cut -d: -f1 /etc/passwd。

**29. 在文件中查找包含root的行？**  
grep root 文件名。

**30. find按文件大小筛选的选项？**  
-size，如 find . -size +10M。

**31. more与less功能完全相同。（ ）**  
错；less可前后翻页并向上搜索，more只能向后。

**32. wc -l严格统计换行符个数。（ ）**  
对。

**33. 统计固定字符串出现总次数（同一行多次分别计数）？**  
grep -o '字符串' 文件名 | wc -l。

**34. 列出当前目录下大于10MB的普通文件？**  
find . -type f -size +10M。

**35. awk中$0和$1分别表示什么？**  
$0为整行，$1为第一个字段。
# 3 文件权限与链接
## 练习题
**1. Linux传统权限的三组对象是什么？**  
owner、group、others（拥有者、所属群组、其他人）。

**2. 将文件 report.txt 的所有者修改为用户 zhangsan，应使用什么命令？**  
`chown zhangsan report.txt`。

**3. 普通文件的r、w、x分别表示什么？**  
r：读文件内容；w：改文件内容（不含删文件）；x：作为程序执行。

**4. 目录的r、w、x分别表示什么？**  
r：列出目录内容；w：改目录内文件名清单（建/删/改名/移动）；x：进入目录成为工作目录。

**5. 为文件 /home/ubuntu/data.txt 创建名为 data_link 的软链接，应使用什么命令？**  
`ln -s /home/ubuntu/data.txt data_link`。

**6. 权限rwxr-xr--对应的八进制是多少？**  
754。

**7. 权限750对应的符号表示是什么？**  
`-rwxr-x---`。

**8. 硬链接可以跨越不同的文件系统创建。（×）**  
错，硬链接不能跨文件系统，也不能链接目录。

**9. 权限640对应的符号表示是什么？**  
`-rw-r-----`。

**10. 将report.txt权限设为所有者可读写、其他人无权限。**  
`chmod 600 report.txt`。

**11. 执行 chmod 777 file 后，所有用户都对该文件具有读、写、执行权限。（√）**  
对，777 即三组均 rwx。

**12. 将project目录权限设为750。**  
`chmod 750 project`。

**13. 将文件所有者改为zhangsan。**  
`chown zhangsan 文件名`。

**14. 同时修改所有者和所属组为zhangsan。**  
`chown zhangsan:zhangsan 文件名`。

**15. chmod和chown有何区别？**  
chmod 改权限（及SUID/SGID/SBIT），chown 改拥有者（也可连带改群组）。

**16. 如何建立指向/home/ubuntu/data.txt的软链接data_link？**  
`ln -s /home/ubuntu/data.txt data_link`。

**17. 如何建立文件file的硬链接hardlink？**  
`ln file hardlink`。

**18. 硬链接能跨文件系统吗？**  
不能。

**19. 软链接指向的路径被删除后会怎样？**  
软链接会“开不了”，无法读取目标文件。

**20. 删除文件名所需权限主要取决于什么？**  
取决于该文件所在目录的 w 权限（还需 x 进入目录）。

**21. umask为022时常规新建文件和目录权限？**  
文件 `-rw-r--r--`（644），目录 `drwxr-xr-x`（755）。

**22. chmod 777是否保证所有人一定能访问文件？**  
不保证，还需文件所在目录至少有 x 权限。

**23. 权限644对应的符号表示是什么？**  
`-rw-r--r--`。

**24. 如何递归地把/home/test目录及其下所有内容的所属组改为dev？**  
`chgrp -R dev /home/test`。

**25. 权限755和640分别对应什么符号权限？**  
755：`-rwxr-xr-x`；640：`-rw-r-----`。

**26. chmod命令既可以修改文件权限，也可以修改文件所有者。（×）**  
错，chmod 只改权限，chown 改拥有者。

**27. 软链接是目标文件内容的副本，删除原文件后软链接仍可正常访问。（×）**  
错，软链接是记录目标文件名的新文件，原文件删除后无法访问。

**28. 简述chmod三位数字权限的含义，并写出755和640对应的权限。**  
三位分别为 owner/group/others 的 rwx 之和（r=4,w=2,x=1）；755=`-rwxr-xr-x`，640=`-rw-r-----`。

# 4 用户与用户组
## 练习题
**1. 创建developers用户组。**  
`groupadd developers`。

**2. 创建一个名为 stu 的用户并同时创建其主目录，应使用什么命令？**  
`useradd -m stu`。

**3. 创建stu并同时创建主目录。**  
`useradd -m stu`。

**4. 创建用户时指定登录Shell为/bin/bash。**  
`useradd -m -s /bin/bash 用户名`。

**5. 为已有用户 stu 设置登录密码，应使用什么命令？**  
`passwd stu`。

**6. 为已有用户stu设置密码。**  
`passwd stu`。

**7. 将已有用户stu追加到sudo附加组。**  
`usermod -aG sudo stu`。

**8. 删除用户 stu 及其主目录，应使用什么命令？**  
`userdel -r stu`。

**9. usermod -aG与单独-G有何区别？**  
`-aG` 保留原附加组并追加，`-G` 会覆盖原有附加组。

**10. 修改stu的Shell为/bin/bash。**  
`usermod -s /bin/bash stu`。

**11. 删除用户组应使用 groupdel 命令。（√）**  
对，删除群组用 `groupdel 群组名`。

**12. 如何显示某个用户的UID和所属组？**  
`id 用户名`。

**13. 如何查看developers组数据库信息？**  
`grep '^developers:' /etc/group`。

**14. 某实验室需要为两名学生开设账号并指定所属组，请按下列要求写出相应的命令：**  
（1）创建用户组 developers；  
`groupadd developers`。

（2）创建用户 stu1、stu2，均为其创建主目录，并将二者的附加组指定为 developers；  
`useradd -m -G developers stu1; useradd -m -G developers stu2`。

（3）将 stu1 加入 sudo 组；  
`usermod -aG sudo stu1`。

（4）将 stu2 的登录 Shell 设置为 /bin/bash；  
`usermod -s /bin/bash stu2`。

（5）锁定用户 stu2 的账号，并查看 developers 组的成员信息。  
`usermod -L stu2; grep '^developers:' /etc/group`。

**15. 如何删除stu及其主目录？**  
`userdel -r stu`。

**16. 如何删除developers组？**  
`groupdel developers`。

**17. 如何锁定stu的密码认证？**  
`usermod -L stu`。

**18. 锁密码是否必然阻止SSH公钥登录？**  
不一定；锁定密码认证不等同于禁用账号所有登录方式。

**19. 在哪里通常查看本地账号基本信息？**  
`/etc/passwd`。

**20. 设置stu密码最大有效期30天。**  
`chage -M 30 stu`。

**21. 如何在新建用户时指定developers为附加组？**  
`useradd -m -G developers 用户名`。

**22. id命令的作用是什么？**  
显示用户的UID、GID及所属群组信息。

**23. 如何把已有用户stu的登录名修改为student？**  
`usermod -l student stu`。

**24. 创建dev用户组应使用什么命令？**  
`groupadd dev`。

**25. userdel -r stu 会删除系统上所有属于stu的文件。（×）**  
错；`userdel -r` 删除账号和主目录等信息，但不是扫描删除系统上所有属于该用户的文件。

**26. 写出五个常用的用户/组管理命令并说明作用。**  
`useradd`创建用户；`passwd`设置密码；`usermod`修改用户；`userdel`删除用户；`groupadd`创建组。

**27. 如何非交互式地为新建用户stu设置密码stu123，并将其加入sudo组？**  
`useradd -m stu; echo 'stu:stu123' | chpasswd; usermod -aG sudo stu`。

**28. 如何将用户stu的密码最大有效期设置为30天？**  
`chage -M 30 stu`。

**29. 如何查看当前所有登录用户以及当前有效用户名？**  
`who`；`whoami`。

**30. 实验室需要创建用户stu并完成以下配置：创建主目录和同名主组、设置密码stu123、加入sudo组、密码30天过期、在主目录下建立work目录并把属主属组设为stu:stu。请写出完整命令。**  
`useradd -m stu; echo 'stu:stu123' | chpasswd; usermod -aG sudo stu; chage -M 30 stu; mkdir /home/stu/work; chown stu:stu /home/stu/work`。

