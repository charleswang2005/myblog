---
date: 2026-12-15T00:04:09+08:00
lastmod: 2026-12-15T11:13:35+08:00
---


#### 练习题



### 5 进程与作业控制

#### 知识讲解

**1. 程序与进程。** 程序是可执行的代码，进程是程序运行时的实例。PID是进程标识号，PPID是父进程标识号；同一程序可以有多个进程。进程会消耗CPU、内存等资源。

**2. 观察进程。** `ps`显示某个时刻的进程快照，`top`动态刷新。`ps aux`常用于查看当前环境可见的进程及 `%CPU`、`%MEM` 等；`ps -u ubuntu`查看指定用户进程。`ps -p 1234 -o pid,cmd`查看指定PID，`pgrep -a sshd`显示匹配名称的PID和命令行；结果受到权限、进程名称和命名空间等因素影响。

**3. 前台、后台和作业。** 前台作业占用终端交互；在命令后加`&`可让它作为后台作业运行。`$!`记录当前Shell最近启动的后台任务PID；`jobs`显示当前Shell的作业。`Ctrl+Z`通常暂停前台作业，`bg %1`使编号为1的作业在后台继续，`fg %1`将其转为前台。

```bash
bash /home/ubuntu/check.sh &
pid=$!
echo "$pid"
ps -p "$pid" -o pid,cmd
kill "$pid"
```

示例假设脚本存在且在查看前仍未结束。`%1`是Shell作业编号，不能直接当成PID；关闭终端后后台进程是否继续运行取决于Shell和会话配置。

**4. 终止进程。** `kill 1234`默认发送SIGTERM，目标程序可清理资源，但也可能处理或忽略信号，因此不保证立即退出。确有必要时可考虑SIGKILL，但它不能让程序完成正常清理。只应操作自己有权限控制且已确认身份的进程。

#### 练习题

**1. 什么是PID？**  
参考答案：进程标识号。

**2. 要查看系统中所有进程的详细信息（包括 CPU 与内存占用率），应使用什么命令？**  
参考答案：ps aux。

**3. 什么是PPID？**  
参考答案：父进程的进程标识号。

**4. 如何查看当前系统可见进程快照及CPU内存列？**  
参考答案：`ps aux`。

**5.** 简述 ps 与 top 两个命令的作用与区别，并写出查看指定用户（如 ubuntu）正在运行进程的命令。

**参考答案：**ps展示某时刻进程快照，top动态刷新进程状态及资源用量。查看ubuntu进程可用 `ps -u ubuntu`。

**6. 如何查看ubuntu用户的进程？**  
参考答案：`ps -u ubuntu`。

**7. 如何动态查看进程？**  
参考答案：`top`，通常按q退出。

**8. 如何让程序后台运行？**  
参考答案：在命令末尾加 `&`。

**9. 如何得到最近启动后台任务的PID？**  
参考答案：在同一Shell中立即运行 `echo $!`。

**10. 如何查看当前Shell的后台作业？**  
参考答案：`jobs`；作业编号与PID不是同一概念。

**11. 如何把当前Shell中的某个作业转到前台？**  
参考答案：`fg %1`，其中1是作业编号。

**12. 如何把已暂停的作业转到后台继续？**  
参考答案：`bg %1`。

**13. 如何查看指定PID的进程？**  
参考答案：`ps -p 1234 -o pid,cmd`。

**14. 如何向进程1234发送默认终止信号？**  
参考答案：`kill 1234`，默认SIGTERM。

**15. kill发送SIGTERM后进程一定退出吗？**  
参考答案：不一定；进程可捕获或忽略SIGTERM。

**16. 如何查看sshd进程及其PID？**  
参考答案：`pgrep -a sshd`；显示结果依系统进程命名而定。

**17. Ctrl+Z通常用于什么？**  
参考答案：暂停前台作业，后续可使用bg或fg。

### 6 存储 挂载与归档

#### 知识讲解

**1. 磁盘、分区与文件系统。** 磁盘是块设备，分区是对磁盘的逻辑划分；文件系统负责组织文件和目录。设备名如 `/dev/sdb1`只是示例，并非所有U盘都固定使用该名称。`lsblk`查看块设备树，`sudo blkid`查看已有的UUID、卷标及类型信息。

**2. 容量与内存。** `df -h`显示已挂载文件系统的容量、已用和可用空间；`df -h /mnt/usb`查看该路径所在文件系统。`du -sh /var/log`估算目录占用，`-s`汇总、`-h`便于阅读。`free -h`查看内存和交换空间，不能代替df。

**3. 挂载和卸载。** 挂载是将一个文件系统接入目录树的挂载点；挂载期间，挂载点原有内容通常被暂时遮蔽。示例假定已确认分区与文件系统可用：

```bash
lsblk
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
findmnt /mnt/usb
df -h /mnt/usb
sudo umount /mnt/usb
```

`/etc/fstab`用于记录文件系统、挂载点、文件系统类型及选项等，通常供系统启动及`mount -a`使用。卸载提示busy时，检查终端是否位于挂载目录、是否有进程打开其中的文件或存在子挂载；退出目录、关闭占用后再卸载。

**4. 检查与创建文件系统。** `fsck`是调用具体文件系统检查工具的前端，例如对已卸载的ext4文件系统可用 `sudo fsck /dev/sdb1` 并按提示处理；实际支持与修复行为依文件系统而异。`mkfs`用于创建文件系统，不是检查命令；操作错误设备可能破坏数据。根分区通常通过启动阶段或救援环境处理，不能简单假设挂载状态下修复安全。

**5. 打包、压缩和解压。** tar将文件组织成归档，gzip压缩数据；`tar -czf`组合完成，`-c`创建、`-z`使用gzip、`-f`指定归档文件，`-x`提取、`-v`显示过程。`gzip -r`可以分别递归压缩目录中的文件，但不会把目录合并成一个归档。

```bash
tar -czf data.tar.gz -C /home/ubuntu data
tar -tzf data.tar.gz                    # 查看归档内容
tar -xzf data.tar.gz -C /tmp           # 得到 /tmp/data
```

`-C /home/ubuntu data`让归档成员从`data`开始；直接将绝对路径作为归档对象，常见GNU tar默认会去掉开头的`/`，但仍保留`home/ubuntu/data`层级。`gzip -d data.tar.gz`一般只解压成`data.tar`，并不展开归档。

**6. bzip2与zip格式。** tar可通过`-j`调用bzip2压缩（扩展名通常为`.tar.bz2`或`.tbz2`）：`tar -cjvf arch.tar.bz2 dir`创建，`tar -xjvf arch.tar.bz2`解压；bzip2通常比gzip压缩率更高但速度更慢。`-z`是gzip，`-j`是bzip2，`-J`是xz。对于`.zip`格式，tar不能直接处理，需使用`zip -r arch.zip dir`压缩、`unzip arch.zip`解压。

**7. blkid与卸载方式。** `sudo blkid`列出块设备上的文件系统类型、UUID和LABEL，常用于/etc/fstab中按UUID挂载。`umount`既可用挂载点指定（`umount /mnt/usb`），也可用设备文件指定（`umount /dev/sdb1`），二者等效，前提是挂载关系明确。

**8. “device is busy”排错。** 卸载失败提示设备忙时，常见原因：①某终端的当前工作目录就在挂载点或其子目录下；②有进程打开了其中的文件；③挂载点上还叠挂了其他文件系统（子挂载）。处理步骤：先`cd /`离开挂载目录；用`sudo fuser -vm /mnt/usb`或`sudo lsof +D /mnt/usb`查找占用进程；如有子挂载先按依赖顺序卸载；关闭占用后再`umount`。`sync`只是把缓存写回磁盘，不能解除占用；不建议把强制卸载（`umount -l`懒卸载或`-f`）作为首选。

#### 练习题

**1. 查看磁盘及分区树。**  
参考答案：`lsblk`。

**2. 解压归档文件 data.tar.gz 到当前目录，应使用什么命令？**  
参考答案：tar -zxvf data.tar.gz。

**3. 查看块设备文件系统UUID和卷标。**  
参考答案：`sudo blkid`；输出取决于设备上已有的元数据。

**4. 查看文件系统空间使用率。**  
参考答案：`df -h`。

**5. 以树形结构显示系统中磁盘及分区信息的命令是什么？**  
参考答案：lsblk。

**6. 查看/var/log目录总占用空间。**  
参考答案：`sudo du -sh /var/log`。

**7. free -h显示什么？**  
参考答案：内存和交换空间使用情况，不是磁盘分区容量。

**8. 检查并修复已卸载的文件系统 /dev/sdb1 的命令是什么？**  
参考答案：fsck /dev/sdb1。

**9. 什么是挂载点？**  
参考答案：把某个文件系统接入目录树所用的目录。

**10. 创建U盘挂载目录。**  
参考答案：`sudo mkdir -p /mnt/usb`。

**11.** gzip 命令可以直接压缩一个目录及其中的所有文件。（   ）

**参考答案：错。** gzip -r可递归逐个压缩目录中的文件，但不把目录归档为单个gzip文件。

**12. 将/dev/sdb1挂载到/mnt/usb。**  
参考答案：`sudo mount /dev/sdb1 /mnt/usb`；设备及文件系统应符合题设。

**13. 查看挂载点对应的挂载信息。**  
参考答案：`findmnt /mnt/usb`。

**14.** free 命令用于查看磁盘分区的使用情况。（   ）

**参考答案：错。** free查看内存及交换空间，磁盘空间一般用df或du。

**15. 卸载/mnt/usb。**  
参考答案：`sudo umount /mnt/usb`。

**16. 卸载时报device is busy的常见原因？**  
参考答案：有进程占用文件或终端工作目录位于挂载点中；退出目录并关闭占用后再卸载。

**17.** fsck 命令通常应在文件系统已挂载的情况下对根分区执行。（   ）

**参考答案：错。** 通常应离线或卸载目标文件系统后检查修复，根文件系统可由救援环境处理。

**18. 如何检查和按提示修复已卸载的ext4分区？**  
参考答案：`sudo fsck /dev/sdb1`；具体应使用适用文件系统的检查器。

**19. mkfs与fsck有何区别？**  
参考答案：mkfs创建文件系统，fsck检查并可修复受支持的文件系统。

**20.** 简述 df 与 du 两个命令的区别，并说明查看磁盘分区使用情况、查看某目录占用空间时分别应使用哪个命令及常用选项。

**参考答案：**df显示文件所在文件系统的总容量及使用情况，如 `df -h`；du估算文件或目录占用空间，如 `du -sh /var/log`。

**21. 如何将data目录打包压缩成data.tar.gz？**  
参考答案：`tar -czf data.tar.gz data`。

**22. 如何解压data.tar.gz到/tmp？**  
参考答案：`tar -xzf data.tar.gz -C /tmp`；目标位置由归档内成员路径决定。

**23.** 简述 Linux 中“挂载”的含义，并说明 mount、umount 命令和 /etc/fstab 文件的作用。

**参考答案：**挂载是将文件系统接入目录树指定挂载点；mount挂载，umount卸载；/etc/fstab保存文件系统、挂载点和选项等配置。

**24. 如何确保/home/ubuntu/data解压后得到/tmp/data？**  
参考答案：先执行 `tar -czf data.tar.gz -C /home/ubuntu data`，再解压到/tmp。

**25. gzip -d data.tar.gz是否会自动展开tar？**  
参考答案：不会；通常仅解除gzip层，得到data.tar。

**26. gzip -r目录会生成单个目录归档文件吗？**  
参考答案：不会；它递归地分别压缩目录中的文件，不负责合并归档。

**27. tar中c、x、z、f分别代表什么？**  
参考答案：创建、提取、使用gzip、指定归档文件名。

**28. tar命令中-c、-j、-v、-f组合在一起表示什么？**  
参考答案：`-c`创建归档、`-j`使用bzip2压缩、`-v`显示处理过程、`-f`指定归档文件名；组合即`tar -cjvf arch.tar.bz2 dir`。

**29. 解压ZIP格式压缩包应使用什么命令？**  
参考答案：`unzip arch.zip`；对应的压缩命令是`zip -r arch.zip dir`（tar不直接处理zip格式）。

**30. blkid命令的作用是什么？**  
参考答案：列出块设备上的文件系统类型、UUID和LABEL等元数据，常用于在/etc/fstab中按UUID挂载。

**31. 如何通过设备文件名卸载已挂载的/dev/sdb1？**  
参考答案：`sudo umount /dev/sdb1`；等价于`sudo umount /mnt/挂载点`。

**32.** tar只负责把多个文件归档，不能同时调用gzip或bzip2进行压缩。（   ）

**参考答案：错。** tar可通过`-z`调用gzip、`-j`调用bzip2、`-J`调用xz，`tar -czf`本身就是正常用法。

**33.** df和du都可用于查看磁盘空间，二者作用完全相同。（   ）

**参考答案：错。** df报告文件系统整体的容量与使用情况（`df -h`）；du估算指定目录或文件自身占用的磁盘块（`du -sh dir`）。df即使传入文件路径，报告的也是该文件所在文件系统的整体空间，不是该文件自身大小。

**34. bzip2与gzip在压缩特性上有何区别？**  
参考答案：bzip2通常压缩率更高（压缩后文件更小）但压缩速度更慢；gzip速度更快、应用更广。tar中`-j`对应bzip2，`-z`对应gzip。

**35. 卸载U盘时提示"device is busy"，可能有哪些原因？应如何处理？**  
参考答案：
常见原因：①终端当前目录仍在挂载点或其子目录中；②有进程打开了其中的文件；③挂载点上存在子挂载。
处理：先`cd /`离开挂载目录；用`sudo fuser -vm /mnt/usb`或`sudo lsof +D /mnt/usb`查找占用进程；按依赖顺序先卸载子挂载；关闭占用进程后再`sudo umount /mnt/usb`。`sync`不能解除占用，不建议把强制卸载作为首选。

**36. 综合操作：假设U盘分区为/dev/sdb1，要求完成：查看块设备、创建挂载点、挂载、把/home/ubuntu/data打包压缩成data.tar.gz并复制到U盘、查看挂载信息、最后离开挂载目录并卸载。请写出完整命令。**

**参考答案：**

```bash
lsblk
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
tar -czf data.tar.gz -C /home/ubuntu data
sudo cp data.tar.gz /mnt/usb/
findmnt /mnt/usb
cd /
sudo umount /mnt/usb
```

读取data若需权限可在tar前加sudo；备份本身不需要在挂载目录内打包。

### 7 网络与远程管理

#### 知识讲解

**1. 地址、路由与网关。** IP地址用于网络通信中的寻址；网络接口可以配置一个或多个地址。路由表决定目标流量从哪个接口及下一跳转发；默认路由用于没有更具体匹配项的目标，其中`via`后通常是默认网关。

```bash
ip a
ip -4 route
ip -4 route show default
```

如果输出为 `default via 192.168.1.1 dev eth0`，网关是192.168.1.1，接口是eth0；实际地址因环境而异。`ping -c 4 192.168.1.1`发送4次ICMP回显请求；没有应答也可能是对端或防火墙不响应ICMP，不能单凭它断定全部网络服务不可用。

**2. DNS与域名。** DNS将域名与IP等资源记录关联。`nslookup www.example.com`可查询DNS，需相关工具和网络配置可用。`resolvectl status`可查看使用systemd-resolved时的DNS状态；`cat /etc/resolv.conf`查看传统解析器配置，该文件有时仅指向本机代理 `127.0.0.53`，不必然显示上游DNS地址。

**3. SSH远程登录与SCP复制。** SSH通常提供加密传输和主机身份验证；传统Telnet通常明文。SSH默认端口22，HTTP默认80，HTTPS默认443。

```bash
ssh ubuntu@192.168.1.100
scp /home/ubuntu/report.txt ubuntu@192.168.1.100:/home/ubuntu/
```

SCP格式为`scp 源 目标`，远程位置写成`用户名@主机:路径`。是否成功取决于主机可达、SSH服务运行、账户认证和文件权限；上述地址和用户名仅是例子。

**4. 端口和监听状态。** 服务监听某个地址和端口，表示其套接字处于监听状态。`sudo ss -tlnp`中，`-t`表示TCP、`-l`表示监听、`-n`以数字显示、`-p`显示相关进程；sudo通常有助于查看其他用户进程信息。

```bash
sudo ss -tlnp
sudo ss -ltnp 'sport = :22'
```

22端口处于监听状态并不能单独证明远程登录一定成功，还需考虑防火墙和认证条件。

**5. 精确端口过滤与自动提取网关。** 用`ss`的状态过滤器可以精确匹配本地端口，避免`grep 22`误匹配2222、地址列等：

```bash
sudo ss -ltnp 'sport = :22'
gateway=$(ip -4 route show default | awk '$1=="default" && $2=="via" {print $3; exit}')
ping -c 4 "$gateway"
```

笔试中也可以先`ip route`查看默认路由，从中读出网关地址，再执行`ping -c 4 网关IP`，不应凭空写死192.168.1.1。

**6. DNS查询工具辨析。** `nslookup`（以及`dig`）是专门向DNS服务器查询域名记录的工具；`ping 域名`虽然也会先把域名解析为IP并显示，但它的主要目的是测试连通性，不是专门的DNS查询工具。题目若问“专门用于向DNS服务器查询IP地址的命令”，应选`nslookup`。

**7. scp与SSH。** `scp`基于SSH协议进行加密的远程文件复制，默认使用22端口；新版OpenSSH的scp内部已改用SFTP协议实现，但仍属于SSH安全通道范畴。它与传统明文的`rcp`、`ftp`相对应。

#### 练习题

**1. 查看本机网卡及IP地址。**  
参考答案：`ip a`。

**2. 以安全方式登录远程主机 192.168.1.100，应使用什么命令？**  
参考答案：ssh 192.168.1.100。

**3. 查看IPv4路由表。**  
参考答案：`ip -4 route`。

**4. 如何查看默认路由？**  
参考答案：`ip -4 route show default`。

**5. 查看本机所有 TCP 监听端口及其对应进程，较合适的命令是什么？**  
参考答案：sudo ss -tlnp。

**6. 如何测试到192.168.1.1的连通性？**  
参考答案：`ping -c 4 192.168.1.1`；不响应ICMP不一定代表网络完全不可达。

**7. 如何查询域名的DNS记录？**  
参考答案：`nslookup www.example.com`，工具需已安装。

**8. HTTPS 协议默认使用的端口号是什么？**  
参考答案：443。

**9. 如何查看systemd-resolved的DNS状态？**  
参考答案：`resolvectl status`。

**10. /etc/resolv.conf中的127.0.0.53可能代表什么？**  
参考答案：本地DNS代理地址，不一定是上游DNS服务器。

**11.** SSH 服务默认使用 22 端口，HTTP 服务默认使用 80 端口。（   ）

**参考答案：对。** SSH默认22，HTTP默认80。

**12. SSH的默认端口是什么？**  
参考答案：22。

**13. HTTP与HTTPS的默认端口分别是什么？**  
参考答案：80与443。

**14.** 按下列要求完成远程管理与网络检查：

（1）将本地文件 /home/ubuntu/report.txt 安全复制到远程主机 192.168.1.100 的 /home/ubuntu 目录；

（2）查询域名 www.example.com 对应的 IP 地址；

（3）查看本机 DNS 服务器地址的配置；

（4）说明 ssh 与 telnet 在安全性上的主要区别。

**参考答案：**

```bash
scp /home/ubuntu/report.txt ubuntu@192.168.1.100:/home/ubuntu/
nslookup www.example.com
resolvectl status
```

SSH通常加密传输并支持主机身份验证；传统Telnet通常明文传输。题目未指定远程用户名，上例假定为ubuntu；`cat /etc/resolv.conf`可查看解析器配置，但可能只显示本机DNS代理地址。

**15. 如何通过SSH以ubuntu身份登录192.168.1.100？**  
参考答案：`ssh ubuntu@192.168.1.100`。

**16. SSH相比传统Telnet的主要优点？**  
参考答案：SSH提供加密传输和身份验证；Telnet通常明文。

**17. 如何将本地report.txt复制到远程主机的/home/ubuntu？**  
参考答案：`scp report.txt ubuntu@192.168.1.100:/home/ubuntu/`。

**18. 如何查看TCP监听端口与对应进程？**  
参考答案：`sudo ss -tlnp`。

**19. ss中-t、-l、-n、-p分别表示什么？**  
参考答案：TCP、监听套接字、数字形式、显示进程。

**20. 如何只检查本地TCP 22端口监听？**  
参考答案：`sudo ss -ltnp "sport = :22"`。

**21. 22端口监听能否单独证明SSH登录一定成功？**  
参考答案：不能，还可能受防火墙、认证配置和账户状态影响。

**22. 专门用于向DNS服务器查询www.example.com对应IP地址的命令是什么？**  
参考答案：`nslookup www.example.com`（或`dig www.example.com`）；ping虽然也会解析域名，但它的主要目的是测试连通性，不是专用DNS查询工具。

**23.** scp命令可以通过SSH通道在主机之间安全地复制文件。（   ）

**参考答案：对。** scp基于SSH加密传输，默认使用22端口；新版内部可能改用SFTP协议实现，但仍属于SSH安全通道。

**24. 写出五个常用的网络管理命令并说明作用。**

**参考答案：**
①`ip a`（或`ip addr`）：查看本机网络接口和IP地址；
②`ping 主机`：通过ICMP回显请求测试到目标的连通性与时延；
③`ssh 用户@主机`：加密远程登录目标主机并执行命令；
④`scp 源 目标`：基于SSH在主机间安全复制文件；
⑤`ss`：查看套接字、已建立连接和监听端口等信息（`sudo ss -tlnp`查看TCP监听及对应进程）。

**25. 如何只精确检查本机TCP 22端口是否处于监听状态？**  
参考答案：`sudo ss -ltnp 'sport = :22'`；不要用`ss -ltn | grep 22`，后者可能误匹配2222、地址列等其他包含"22"的内容。

**26. 如何从默认路由中自动提取网关地址并ping 4次？**  
参考答案：

```bash
gateway=$(ip -4 route show default | awk '$1=="default" && $2=="via" {print $3; exit}')
ping -c 4 "$gateway"
```

笔试中也可先`ip route`查看，从`default via 网关IP dev 接口`一行读出网关，再`ping -c 4 网关IP`。ping无应答不一定代表网络不通，对端可能屏蔽ICMP。

### 8 crontab定时任务

#### 知识讲解

**1. cron和crontab是什么。** cron是按计划运行任务的服务；crontab是用户的任务配置表，也是一组管理该配置的命令。每个用户可以有自己的任务表，任务通常以该任务表所属用户身份执行。适用于周期性日志备份、定期检查磁盘、执行脚本等。配置表存在并不代表服务一定在运行；Ubuntu环境可按需查看 `systemctl status cron`。

**2. 管理常用命令。**

```bash
crontab -e         # 编辑当前用户的任务表
crontab -l         # 查看当前用户的任务表
sudo crontab -e    # 编辑root用户的任务表
sudo crontab -l    # 查看root用户的任务表
```

`crontab -r`会删除当前用户的整个任务表，使用前需确认。不要将“查看root任务表”和普通用户的`crontab -l`混淆。

**3. 一条用户crontab的结构。** 以下格式用于`crontab -e`打开的**用户任务表**：

```text
分钟  小时  日期  月份  星期  要执行的命令
```

| 字段  | 常用取值 | 说明                   |
| --- | ---- | -------------------- |
| 分钟  | 0—59 | 每小时的第几分钟             |
| 小时  | 0—23 | 一天的第几小时              |
| 日期  | 1—31 | 每月第几天                |
| 月份  | 1—12 | 第几个月                 |
| 星期  | 0—7  | 0和7通常表示周日，1—6表示周一至周六 |

`/etc/crontab`及`/etc/cron.d/`中的系统任务格式通常在时间字段与命令之间**多一个运行用户名字段**，不能直接与用户任务表混写。不同实现支持的细节可能不同。

**4. 常用时间表达式。** `*`表示该字段所有合法值；逗号表示列举，连字符表示范围，`/`表示步长。

| 时间字段            | 含义                     |
| --------------- | ---------------------- |
| `30 2 * * *`    | 每天02:30                |
| `0 8 * * 1-5`   | 周一至周五08:00             |
| `*/10 * * * *`  | 每小时的00、10、20、30、40、50分 |
| `5 * * * *`     | 每小时第5分钟                |
| `0 3 * * 0`     | 每周日03:00               |
| `0 9 * * 1,3,5` | 周一、周三、周五09:00          |

如 `*/10` 是在该字段范围内按步长匹配，不是从保存任务的时刻开始计时。对于常见cron，当“日期”和“星期”字段均被限制时，通常两者**任一匹配**即触发；具体应按所用实现手册核对。

**5. 完整示例。** 假设root可读取日志、`/backup`已存在、相关脚本存在且具有执行权限，使用`sudo crontab -e`加入：

```cron
30 2 * * * cp /var/log/syslog /backup/syslog-$(date +\%Y\%m\%d)
0 8 * * 1-5 /home/ubuntu/check.sh
*/10 * * * * df -h / >> /var/log/disk_usage.log
```

第一条每天02:30复制日志并以当天日期命名；第二条工作日08:00执行脚本；第三条每10分钟把根文件系统的容量信息追加到日志。完成后可用`sudo crontab -l`检查。

**6. 日期中的百分号。** 在常见crontab的命令部分，未转义的`%`会被cron作特殊处理，因此`date +%Y%m%d`直接写入任务表可能导致命令被截断。应在每个百分号前使用**一个**反斜杠：`date +\%Y\%m\%d`。在普通终端手工执行date时则通常写 `date +%Y%m%d`。

**7. 排错步骤。** 先确认cron服务与任务表所属用户，再检查触发时间、时区、绝对路径、脚本执行权限、文件和目标目录的读写权限。cron环境变量可能不同于交互Shell，复杂脚本可以明确使用 `/bin/bash /path/script.sh`；把标准输出和标准错误重定向到有写权限的日志有助于排错。`sudo command >> /var/log/file`中重定向由当前Shell执行，普通用户仍可能因权限不足而失败。

#### 练习题

**1. 如何编辑当前用户的crontab？**  
参考答案：`crontab -e`。

**2. 如何列出当前用户定时任务？**  
参考答案：`crontab -l`。

**3. 普通用户如何编辑root定时任务？**  
参考答案：`sudo crontab -e`。

**4. 用户crontab的五个时间字段依次是什么？**  
参考答案：分钟、小时、日、月、星期。

**5. 每天02:30执行脚本如何写？**  
参考答案：`30 2 * * * /path/script.sh`。

**6. 每周一至周五08:00执行脚本如何写？**  
参考答案：`0 8 * * 1-5 /home/ubuntu/check.sh`。

**7. 每10分钟执行一次如何写？**  
参考答案：`*/10 * * * * 命令`。

**8. 每小时第5分钟执行如何写？**  
参考答案：`5 * * * * 命令`。

**9. 每天02:30备份syslog并在文件名中加日期。**  
参考答案：root的crontab中：`30 2 * * * cp /var/log/syslog /backup/syslog-$(date +\%Y\%m\%d)`；假设目录存在。

**10. 为什么crontab中的日期格式要转义百分号？**  
参考答案：未转义的%会被cron特殊处理；写作`\%`。

**11. 定时任务没有写入/var/log的权限怎么办？**  
参考答案：使用具有适当权限的账号配置任务，或调整目录权限；题目应说明执行身份。

**12. 定时任务可否依赖交互Shell的完整PATH？**  
参考答案：不宜假设；必要时使用命令绝对路径或明确设置PATH。

**13. crontab -l和crontab -e区别？**  
参考答案：前者查看当前用户任务，后者编辑。

**14. 在crontab中同时限制日和星期时一定是同时满足吗？**  
参考答案：常见cron中两者同时限制时通常任一匹配即触发，需根据实现核对。

## 二、命令综合练习

以下情境用于综合练习。假定 Ubuntu 中工具已安装，文件存在，账户和组不存在，操作具有相应权限。实际练习时请使用自己的测试环境及设备。

### 综合练习1 学生账号与用户组

**题目：**创建名为 labdev 的用户组；创建用户 alice 和 bob，分别创建主目录并加入 labdev 附加组；将 alice 追加到 sudo 组；将 bob 的 Shell 设为 `/bin/bash`；检查两人的用户和组信息。

**参考答案：**

```bash
sudo groupadd labdev
sudo useradd -m -G labdev alice
sudo useradd -m -G labdev bob
sudo usermod -aG sudo alice
sudo usermod -s /bin/bash bob
id alice
id bob
getent group labdev
```

**要点：**`-aG`用于追加已有用户的附加组；不要把附加组与主组混淆。组数据库成员字段不一定列出以该组为主组的用户，查询个人所属组时可用 `id 用户名`。

### 综合练习2 文件与权限

**题目：**在当前用户主目录建立 `practice`，新建 `note.txt`，写入 `Hello Linux`；将文件权限改为640；创建同目录软链接 `note_link`；以长格式查看。

**参考答案：**

```bash
mkdir -p "$HOME/practice"
printf '%s\n' 'Hello Linux' > "$HOME/practice/note.txt"
chmod 640 "$HOME/practice/note.txt"
ln -s "$HOME/practice/note.txt" "$HOME/practice/note_link"
ls -l "$HOME/practice"
```

**要点：**`640`对应 `rw-r-----`；`>`覆盖内容。删除目标路径后，软链接通常悬空。

### 综合练习3 进程的后台运行

**题目：**假设 `/home/ubuntu/check.sh` 存在且会持续运行，使用Bash启动到后台，保存并显示PID，查看进程并向其发送默认终止信号。

**参考答案：**

```bash
bash /home/ubuntu/check.sh &
pid=$!
printf 'PID=%s\n' "$pid"
ps -p "$pid" -o pid,cmd
kill "$pid"
```

**要点：**`$!`应在同一Shell启动后台任务后及时读取；`kill`默认发出SIGTERM，不能保证程序立即退出。`jobs`仅显示当前Shell管理的作业。

### 综合练习4 文件系统与U盘

**题目：**查看块设备；假设U盘分区为 `/dev/sdb1`，挂载至 `/mnt/usb`；查看容量及挂载情况；最后卸载。

**参考答案：**

```bash
lsblk
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
df -h /mnt/usb
findmnt /mnt/usb
sudo umount /mnt/usb
```

**要点：**实际设备名不一定是 `/dev/sdb1`，应先确认；卸载提示 busy 时，先退出挂载目录，结束文件占用并处理子挂载，再尝试卸载。

### 综合练习5 定时任务

**题目：**以root身份配置以下任务：每天02:30备份 `/var/log/syslog` 到 `/backup`，名称含当天日期；工作日08:00执行 `/home/ubuntu/check.sh`；每10分钟把根文件系统使用情况追加到 `/var/log/disk_usage.log`。

**参考答案：**先运行 `sudo crontab -e`，写入：

```cron
30 2 * * * cp /var/log/syslog /backup/syslog-$(date +\%Y\%m\%d)
0 8 * * 1-5 /home/ubuntu/check.sh
*/10 * * * * df -h / >> /var/log/disk_usage.log
```

用 `sudo crontab -l` 查看。假设 `/backup` 目录存在、日志路径存在、脚本可执行，cron服务运行。若脚本不可执行但可以由Bash解释，可用 `/bin/bash /home/ubuntu/check.sh`。

### 综合练习6 网络与远程复制

**题目：**查看本机IP及默认网关；假设网关为 `192.168.1.1`，测试4次；查询 `www.example.com`；将 `/home/ubuntu/report.txt` 复制到 `192.168.1.100` 的ubuntu用户主目录。

**参考答案：**

```bash
ip a
ip -4 route show default
ping -c 4 192.168.1.1
nslookup www.example.com
scp /home/ubuntu/report.txt ubuntu@192.168.1.100:/home/ubuntu/
```

**要点：**网关地址在实际系统中应从路由表读取，而非固定为本例地址。远程复制要求远程服务、账户权限、认证和网络条件满足要求。

### 综合练习7 日志与管道

**题目：**从 `/var/log/syslog` 统计包含 `error` 的行数，忽略大小写；显示前5个匹配行及其在原文件中的行号；查询当前目录中大小写无关的error匹配。

**参考答案：**

```bash
grep -ic 'error' /var/log/syslog
grep -in 'error' /var/log/syslog | head -n 5
grep -i 'error' ./*
```

最后一条匹配当前目录通配符展开得到的文件；若包含目录或无匹配文件，可能产生提示，并不递归搜索子目录。`grep -c`统计的是匹配行数。

### 综合练习8 文件归档与恢复

**题目：**将 `/home/ubuntu/data` 打包为 `data.tar.gz`，再解压到 `/tmp`，使解压后的目录为 `/tmp/data`；列出解压结果。

**参考答案：**

```bash
tar -czf data.tar.gz -C /home/ubuntu data
tar -xzf data.tar.gz -C /tmp
ls -ld /tmp/data
```

**要点：**归档内保存 `data/...`，解压到 `/tmp` 才会得到 `/tmp/data`；解压前应确认目标环境和归档内容。

### 综合练习9 Shell脚本统计目录条目

**题目：**编写脚本 `count_files.sh`，接收一个目录路径作为命令行第一个参数，统计该目录**直接子项**中普通文件和子目录的个数（包含隐藏项，不递归、不跟随符号链接、不计目录自身）。脚本须检查参数个数和目录是否存在，分别输出两个计数。

**参考答案：**

```bash
#!/bin/bash
if [ "$#" -ne 1 ] || [ -z "$1" ]; then
    printf '用法：%s 目录\n' "$0" >&2
    exit 1
fi

if [ ! -d "$1" ]; then
    printf '目录不存在或无法访问：%s\n' "$1" >&2
    exit 1
fi

records=$(find "$1" -mindepth 1 -maxdepth 1 -printf '%y\n')
files=0; dirs=0
while IFS= read -r kind; do
    case "$kind" in
        f) files=$((files + 1)) ;;
        d) dirs=$((dirs + 1)) ;;
    esac
done <<< "$records"

printf '普通文件个数：%s\n子目录个数：%s\n' "$files" "$dirs"
```

运行：`bash count_files.sh /home/stu/work`。

**要点：**`-mindepth 1 -maxdepth 1`限定只看直接子项、不包含目录自身；`-printf '%y\n'`输出对象类型字符（`f`/`d`/`l`），文件名即使含换行也不会造成误计数。不要把`ls -l | grep '^-' | wc -l`当唯一答案，因为它会遗漏隐藏文件。若要求递归统计，去掉`-maxdepth 1`即可。

### 综合练习10 auth.log登录失败分析

**题目：**对 `/var/log/auth.log` 完成：(1)查看最后10行；(2)统计包含固定字符串`Failed password`的行数；(3)显示这些匹配行及其在原文件中的行号；(4)统计该字符串在整个日志中出现的总次数（同一行出现多次要分别计数）；(5)对包含该字符串的行，提取以空白分隔的第1字段，按字典序排序去重。

**参考答案：**

```bash
# (1) 最后10行
tail -n 10 /var/log/auth.log

# (2) 包含该字符串的行数
grep -cF 'Failed password' /var/log/auth.log

# (3) 匹配行及其原文件行号
grep -nF 'Failed password' /var/log/auth.log

# (4) 字符串出现总次数
grep -oF 'Failed password' /var/log/auth.log | wc -l

# (5) 提取第1字段并排序去重
grep -F 'Failed password' /var/log/auth.log | awk '{print $1}' | sort -u
```

**要点：**`-F`按固定字符串匹配，不解析正则；`grep -c`计行数，`grep -o ... | wc -l`计出现次数，两者口径不同；`sort | uniq`与`sort -u`等价，但未经排序直接`uniq`只去除相邻重复。日志无读取权限时在命令前加`sudo`。第(5)问默认按空白分隔取第1字段，传统syslog中可能是月份，ISO时间格式中可能是完整时间戳，没有日志样例时不要把它硬解释为日期、用户名或来源IP。

## 三、课程知识点速查

### 1 常用命令对应关系

| 目标            | 常用命令                                 | 记忆提示         |
| ------------- | ------------------------------------ | ------------ |
| 查看当前位置        | `pwd`                                | 工作目录         |
| 列出文件详情        | `ls -l`                              | 长格式          |
| 查看命令手册        | `man cp`                             | 手册           |
| 分页浏览          | `less file`                          | 可前后滚动        |
| 前3行 / 后10行    | `head -n 3 file` / `tail -n 10 file` | 头与尾          |
| 查找与忽略大小写      | `grep -i 'error' file`               | `-i`忽略大小写    |
| 统计行数          | `wc -l file`                         | 统计换行符        |
| 创建目录          | `mkdir -p dir`                       | 可创建多层目录      |
| 修改权限          | `chmod 750 dir`                      | 改变权限位        |
| 更改所有者与组       | `chown user:group file`              | 改变所有权        |
| 创建软链接         | `ln -s target link`                  | 目标在前、链接在后    |
| 创建用户和主目录      | `useradd -m user`                    | 通常需管理权限      |
| 追加用户附加组       | `usermod -aG group user`             | `-a`为追加      |
| 查看用户身份        | `id user`                            | UID和组        |
| 进程快照 / 动态     | `ps aux` / `top`                     | 静态与动态        |
| 后台运行 / PID    | `command &` / `echo $!`              | 同一Shell中查看   |
| 文件系统空间 / 目录空间 | `df -h` / `du -sh dir`               | 总体与对象        |
| 查看磁盘分区        | `lsblk`                              | 块设备树         |
| 挂载 / 卸载       | `mount` / `umount`                   | 注意拼写         |
| 远程登录 / 复制     | `ssh` / `scp`                        | 基于SSH        |
| IP与路由         | `ip a` / `ip route`                  | 接口与路由        |
| 监听端口          | `sudo ss -tlnp`                      | TCP、监听、数字、进程 |
| 定时任务          | `crontab -e` / `crontab -l`          | 编辑与查看        |
| 以其他用户身份执行单条命令 | `sudo cmd`                           | 区别于su        |
| 排序 / 排序去重     | `sort f` / `sort -u f`               | uniq只去相邻重复   |
| 按分隔符取字段       | `awk -F ':' '{print $1}' f`          | `$1`第1字段     |
| 按大小/名称查找      | `find . -size +10M -type f`          | 递归遍历         |
| 递归改组          | `chgrp -R dev dir`                   | 与chown -R配合  |
| bzip2归档压缩     | `tar -cjvf a.tar.bz2 dir`            | `-j`=bzip2   |
| 解压ZIP         | `unzip a.zip`                        | zip对应压缩      |
| 查看块设备UUID     | `sudo blkid`                         | 供fstab使用     |
| 非交互设密码        | `echo 'u:p' \| sudo chpasswd`        | 脚本场景         |
| 改登录名          | `usermod -l new old`                 | 不改主目录        |
| 密码有效期         | `chage -M 30 user`                   | 30天必须改密      |
| 组管理           | `gpasswd -a user group`              | 不是个人密码       |
| 列出登录用户        | `who` / `w`                          | 当前会话         |
| 当前有效用户        | `whoami` / `logname`                 | sudo后可能不同    |
| 精确端口过滤        | `sudo ss -ltnp 'sport = :22'`        | 避免grep误匹配    |
| DNS专用查询       | `nslookup 域名`                        | 区别于ping      |

### 2 权限数字速查

| 数字  | 权限    | 数字  | 权限    |
| --- | ----- | --- | ----- |
| 0   | `---` | 4   | `r--` |
| 1   | `--x` | 5   | `r-x` |
| 2   | `-w-` | 6   | `rw-` |
| 3   | `-wx` | 7   | `rwx` |

三位依次代表所有者、所属组、其他用户。例如750＝`rwxr-x---`，640＝`rw-r-----`，600＝`rw-------`。

### 3 定时任务速查

```text
分钟  小时  日期  月份  星期  要执行的命令
```

| 要求          | 时间部分           |
| ----------- | -------------- |
| 每天02:30     | `30 2 * * *`   |
| 每周一至周五08:00 | `0 8 * * 1-5`  |
| 每10分钟       | `*/10 * * * *` |
| 每小时第5分钟     | `5 * * * *`    |
| 每周日03:00    | `0 3 * * 0`    |

在用户的crontab里，命令部分的`%`需要转义；若日期和星期均被限制，常见cron实现通常按任一匹配触发。实际任务还需保证执行者权限、目录和命令路径正确。

### 4 常见对比

- **ps与top：**前者通常展示快照，后者动态刷新。
- **df与du：**前者看文件系统空间，后者估算文件或目录占用。
- **free与df：**前者看内存与交换空间，后者看文件系统空间。
- **chmod与chown：**前者改权限位，后者改所有者或所属组。
- **软链接与硬链接：**前者保存目标路径，可跨文件系统；后者是同一文件系统内指向同一文件对象的另一个目录项。
- **SSH与Telnet：**SSH通常加密并支持身份验证；传统Telnet通常明文。
- **gzip与tar：**gzip主要压缩数据，tar负责归档；`tar -czf`可以组合完成归档压缩。`gzip -r`可递归逐文件压缩，不是合并为单个目录归档。
- **匹配行数与出现次数：**`grep -c`计行；`grep -oF ... | wc -l`可计非重叠匹配次数。
- **more与less：**less支持前后方向键滚动、PageUp/PageDown翻页和搜索；more早期只能向前翻页，功能较弱。问“既能向前又能向后翻页”选less。
- **chmod与chown/chgrp：**chmod改权限位；chown改属主（可同时改属组）；chgrp只改属组，`-R`递归。
- **sudo与su：**sudo在授权策略下以其他用户身份（默认root）执行单条命令，输入当前用户密码并记录日志；su切换身份，通常需要目标用户密码。
- **nslookup与ping：**nslookup/dig是专门向DNS服务器查询域名记录的工具；ping虽会先解析域名，但主要目的是测试连通性。
- **whoami与logname：**whoami显示当前有效用户（经su/sudo切换后显示切换后的身份）；logname显示原始登录用户名，不受切换影响。
- **gzip与bzip2：**gzip速度快、应用广；bzip2压缩率更高但更慢。tar中`-z`对应gzip，`-j`对应bzip2，`-J`对应xz。
- **tar与zip：**tar负责归档，可组合gzip/bzip2/xz压缩；zip是独立的压缩归档格式，用zip/unzip处理。



> （注：部分内容由豆包 AI 生成）
