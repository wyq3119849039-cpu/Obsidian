install operating system  

boot分区   2G 

swap       （个人电脑）够用不给，大于64服务器用就4，小于64到8g。分区虚拟内存，调用硬盘空间作为ram 

var    一把情况下存放日志文件的目录，不专门设置目录的话默认根目录 总容量的1/10   xfs 

/ 分区        全部 

Network setting 

理论知识 

![](data:image/png;base64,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)

不同类型与不同网卡沟通，nat是类似路由器的分配ip，bridged是独立的同一网段的 

输入：Ip ad。  其他Linux：ifconfig如Debian os       有点需要下载net-tools 

反馈：  

lo网卡     本地沟通 

en33网卡   对外网络 

VMware  

nat模式   转换 独立虚拟网卡xx.3----xx.254 

xx.1负责与宿主机的物理网卡沟通     xx.2负责与vm沟通 

通过vmnent8虚拟网卡 

vi nano编辑器    进入后按 a i o都可以进入insert模式     先按esc  后  shift+：   回到最下面，wq保存退出。q！直接退出 

vi /etc/sysconfig/network-scripts/ifcfg-ens33 

Ifcfg  是interface的缩写，cfg是配置Configuration 

etc配置文件的文件夹。八大 

TYPE=Ethernet           网卡类型为以太网 

BOOTPROTO=static或none      静态模式 

ONBOOT=yes             设置开机自启动 

IPADDR=192.168.xxx.xxx     

NETMASK(subnetmusk)=255.255.255.0 

GATEWAY=192.168.XXX.2      

DNS1=223.5.5.5    主阿里云的 

DNS2=8.8.8.8         Google提供的全球DNS 

systemctl restart netwowrk 

Bridge 

通桥接到,vment虚拟网卡0通讯,约等于一台独立的电脑 

1设置完bridged 

2vi /etc/sysconfig/network-scripts/ifcfg-ens33 

3IPADDR=192.168.XXX.XXX             

 GATEWAY=192.168.XXX.1 

4设置edit -virtual network editer-change setting-bridged--下面的bridge connect选择自己用的网卡如ax203----apply 

Host-only 

类似设置 

gatemask=192.168.xxx. 

一般是1，但需要host 输入IP address或ipconfig查看 

DNS options  

China Mainland DNS 

Ali   223.5.5.5   223.6.6.6 

Tencent 119.29.29.29    182.254.166.166 

China mobile 10.0.0.138    10.0.0.139 

China telecom 202.96.182.86   202.96.182.166 

China Unicom  221.5.8.88 221.5.88.188 

Public Network 114.114.114.144 

Global DNS 

Google8.8.8.8   8.8.4.4 

Microsoft 4.2.2.1   4.2.2.2   4.2.2.3 

Cloud Flare 1.1.1.1    1.0.0.1 

IBM   9.9.9.9   149.112.112.112 

Cisco    208.67.222.222     208.67.220.220 

Internet defend  

Firewall  

systemctl status firewalld 

systemctl  stop firewalld 

systemctl  start firewalld 

systemctl restart firewalld 

systemctl disable --now firewalld    开机不自动开启 

会删除两个文件，enabled后又会回来 

systemctl enable --now firewalld 

turnoff selinux   

全拼security enhanced linux 

selinux类似于防火墙 

vi /etc/selinux/config 

#注意是disabled，而不是disable 

#后为注释，不起作用只给人看 

重启生效 

getenforce   查看selinux状态 

getenforce 0    #临时关闭selinux     premissive临时 

更改网络源 

curl -o /etc/yum.repos.d/CentOS-Base.repo  http://mirrors.aliyun.com/repo/Centos-7.repo 

yum clean all 

yum makecache 

yum    repolist 

yum -y update 

yum -y install xxxx 

yum remove xxxx 

yum search xxx 

虚拟机小操作 

Clone 虚拟机（快照） 

右键-mange -clone- 

Mange-delete form disk 

网卡问题 

三大方法     nmtui       nmcli    vim 配置文件 

网络管理终端  不同Linux可能没有 nmtui        全称network manager tui终端 

#addresses后面需要根  /24 

systemctl start NetWorkManager  

systemctl stop  NetWorkManager   

也许你该更新一下 如pacman -S NetWorkManager 

yum install -y NetWorkManger 

网络管理命令行 nmcli nmcli  connection up  <网卡名> #启动连接 nmcli  connection down  <网卡名> #停止连接  

nmcli c modify <网卡名> ipv4.addresses "192.168.20.20/24"  #修改IP地址 ipv4.gateway "192.168.20.2"   #修改网关 ipv4.dns  "223.5.5.5 8.8.8.8"   有些发行版用,隔开  #修改DNS ipv4.method auto  #修改为DHCP模式  

nmcli c add type ethernet ifname ens34 con-name "static-eth" \ ip4 192.168.20.20/24 gw4 192.168.20.2 \ ipv4.dns 223.5.5.5 #ens34 为网卡的设备名，物理名 #static-eth 为网卡的文件名  

#当你的nmtui命令出现管理不了IP地址的时候  或者报错的时候 nmcli  c  reload #重新加载所有连接  

添加额外网卡 

ip link show               nmcli device status  

nmtui     选择Ethernet 

disk分区 

1挂载disk      虚拟系统为关机状态,不开机设置 

machine settings  -----add------hard disk-------next--- 

2  fdisk /dev/sdb   或sdc/d/e/等         

m 帮助       n 建分区     w写入 

3或用tui界面   cfdisk     太小如200m的话GPT不识别 

虚拟raid技术 

软         软件模拟     ！！！！！！不具备什么使用价值，前往不要在生产中使用 

硬         raid卡 

软raid学习方法 

以下命令极其跳跃，无法正常使用 

mdadm    manager MD devies aka linux software raid 

yum install mdadm 

mdadm  --create  /dev/md0   --level=5  --raid-devices=2 dev/sd[b-c]  #md0为raid's name  

lsblk   /dev/vdc 

mdadm   -D    /dev/md0      ##获取信息 

mdadm    -C  /dev/md5   -l 5   --raid-devices=3   /dev/vdb   /dev/vde /dev/vdf 

跳过pv  直接    vg      lv 

mdadm --stop   /dev/md0 

mdadm  --scan 

mkfs.ext4     /dev/md0 

压力测试    

dd  if=anaconda-ks.cfg   of=/dev/null        ##dd类似于cp    input   outpou 记录了2+1 的读入 记录了2+1 的写出 1423字节(1.4 kB)已复制，0.000776199 秒，1.8 MB/秒 

坏掉一块磁盘测试 

mdadm   -C   /dev/md5   -n4   -l5  /dev/vd[b-e] 

mdadm /dev/md5 -f /dev/vdf    ##坏掉f盘 

lsblk
