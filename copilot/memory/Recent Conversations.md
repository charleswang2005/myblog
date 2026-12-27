## 华为路由交换期末配置答疑与丢分修正
**Time:** 2026-12-25 13:05
**Summary:** 用户在华为 VRP 实验（SW1/SW2/SW3 公共区 VLAN 10/20/100、MSTP、VRRP、DHCP 中继、OSPF area 10；R2/R3/R4/SW4 财务区静态路由主备 + BFD；R5/R6 互联网区 area 0、NAT 地址池与服务器映射）中逐问排错，包括 trunk allow-pass vlan all 等价性、R3 下一跳 4.4.4.1 非法（应为 4.4.4.2）、DHCP server-ip 1.1.1.1/2.2.2.1 均属 R1 等问题。随后定位评分丢失的 5 分全部集中在四、3 NAT：R6 缺 acl 2000（rule 5/10）与 nat outbound 2000、R6 G0/0/2 掩码应为 /24 而非 /30、R5 漏 rule 5 permit source 192.168.0.0 0.0.255.255。最后给出笔记的 6 处修订点（含补全 SW4 主默认路由与 BFD 侧、R4 的 Easy IP ACL）及验收命令。
