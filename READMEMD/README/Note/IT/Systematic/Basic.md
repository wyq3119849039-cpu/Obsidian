cloud computing 
laas，paas，saas，maas 
Infrastructure as a Service 
Platform 
Software 
Model 
fuction    
serverless 

| back-end as a service | 后端基础服务，如数据库访问 |
| --------------------- | ------------- |
| fuction as a service  | 最小函数作为服务      |
embedded system  
嵌入式系统，存在于冰箱，风扇等，是非冯诺依曼架构的 
Operating system user interface 
CLI     GUI     NUI  TUI（自然交互如体感，手势） 
Command line interface 
Graphical user interface 
Natural user interface 
TXT user interface 
虚拟机 
vmware 
vitrual box 
virtual machine manager  
IIS          internet information services 
Httpd 
Host  连接到网络的所有计算器都是host 
Server&client    互为共轭的关系 
port  
端口由16位2进制数组成 
知名端口1~1023，用户不可更改 
动态端口1024~65535用完即关 
Internet分类  
按地理 
LAN  （local area network） 
MAN (Metropolitain area network) 
WAN  (Wide Area network) 
按管理方式 
peer to peer 对等网 
client/server客户机/服务器网（域） 
按传输方式 
Point to point network 
Broadcasting network    单播/组播/广播 
OSI      open system interconnection reference model 
理想模型 
高级协议 
Application 
Presentation 
Session 
低级协议 
Transport 
Network 
Data link 
Physcial 
Encapsulation封装  
从上到下封装，从下到上解封装 
osi五层模型    比tcp/ip 多了个物理层 
TCP/IP          
Transmission control protocol /Internet Protocol 
实际应用模型 
Application layer 
Transport Layer 
Internet Layer 
Network Interface layer 
protocol 协议 
protocol stack 协议栈     为了完成通讯,必须使用多层上的多种协议也称协议族protocol suite 
作用:对应层通讯,层级之间无关性 
常见协议栈 
TCP/IP    工业标准,开放式协议,以下的要么死了,要么快死了 
IPX/SPX 
NETBIOS/NETBEUI 
APPLETALK       apple在mac os中的网络协议 
application layer protocol 
这些端口都不一样,使用前记得查询 
file transfer: 
TFTP    trivial file transfer protocol         (trivial琐碎的) 
FTP  file transfer protocol 
NFS  network file system 
Email:  SMTP   simple mail transfer protocol 
Remote:  Telent    teletype network 
Network managerment: SNMP  simple network management protocol 
Nname Management :DNS           domain name system 
TELENT  
TCP/IP 中的一种应用协议,可以为terminal仿真作为支持 
个人理解:类似于ssh的功能 
basic network 
Ip address   Internet protocol address    每个设备在网络中都有一个唯一的编号，用于收发数据。由network id和host id组成    内/外 网卡 
Subnet mask   子网掩码(不是子网端口),subnet 网段划分,确认哪一段是network,那一段是host.转化为二进制后,1位的是network,0位的是host 
Network address   定义：host全为0的地址，用于标识整个子网，不能分配给主机 
示例：192.168.1.0/24 
Broadcast Address    定义：子网中host位全为1的地址 
以上都处于网络层 
注:先理解ip后,以下的NAT(公网ip将网络分享给私有ip)CIDR(更精细划分ip)HDCP(动态分配).都是为了减缓ipv4协议不够用.也包括回收与再分配 
示例例子 
Subnet mask       255.255.255.224    /27 
Ip address           192.168.5.42 
Internet address      192.168.5.32 
Broadcast Address  192.168.5.63 
进制转换 
二转十：等位相加法 
十转二：除二取余法 
 IP地址 二进制  十进制 如192.268.88.18 network ID+host ID 
ip格式与组成 
上图的w的范围是只一串32位的ip的前8位，（非官方称呼，只是图片分为了wxyz区间） 
1首尾段不能为无效地址 
2引导位为第一个.之前的八位。不包括后面的 
3ip地址本身没有地域性，但是分级分配制： 全球 IP 由 IANA 分配给五个洲际互联网注册机构（RIR）。比如亚太地区的 APNIC 拿走了一大块地址，它再分给中国、日本等国家的 ISP。 
4网络地址第一位，127不能使用，环回测试用 
5二进制格式不能全0和全1 
6 CIRD表示法    255.255.255.0/24    其中的/24表示：转化为2进制后，前面共有24个1c（后面讲） 
专用ip&公网ip 
专网 IP (Private IP)： 仅在局部网络（LAN）内部使用的地址。根据 RFC 1918 协议，特定 
的地址段被保留专门用于私有网络。这些地址在不同的私有网络中可以重复使用。 
公网 IP (Public IP)： 在因特网（Internet）上全球唯一的地址，由 IANA 等机构统一分配。 
Subnet/network       都是网段,网络地址 
依据ip的前三位,和相同的subnet mask来确定是否在同一网段.以可以ping到对方为客观层面的依据...Subnet 是在TCP/IP网络上，网络地址(网段)相同，被分配了不同的子网内的host ip 
network和子网subnet  (network不强调子网,是一个大网络，所有subnet都是network.但network不一定是subnet)不过在运维行业内,大家几乎不区分 
缺省：默认的意思 
与运算 
Subnet mask与Ip  =  intetnet address 
VLSM(可变长子网掩码) 提供了在一个主类(A类、B 类、C类)网络内包含多个子网的能力，可以对一个子网再进行子 网划分,使IP地址得到最充分的利用. 划分子网 •-- 就是借用主机号的位充当网络号来扩大网络的个数 •VLSM技术可以避免固定长度子网掩码浪费 
址空间的 问题。  
无类别域间路由CIDR (CLASSLESS INTER-DOMAIN ROUTING) • CIDR是借用网络号充当主机号，来构造大型的网络,帮助减 • 缓IP地址耗尽和路由表增大的问题 • 产生的背景： • • 作用： 1. 已分配的网络数目的增长使路由表大得难以管理，相当程度上降低 了路由器的处理速度。 • 2. 僵化的地址分配方案使很多地址被浪费，尤其是B类地址十分匮 乏。 • 明显减少了路由表的增长 
DHCP 
Dynamic Host Configuration Protocol动态主机配置协议 
上线分配IP,下线回收给别的设备使用 
NAT   network address translation 
DNS domains namr system  
让网址转化为机器可识别的IP address  
remote protocol 
RDP      remote desktop protocol    大部分Windows支持 
RFB      remote frame buffer             图形化远程 
Telnte   命令行界面远程,不加密 
SSH      secure shell     命令行界面远程,加密 
后续补充 
ARP协议：Address Resolutioin Protocol         ip转mac 
arp缓存，有ip-mac对应表 使用命令arp -a查看，通常几分钟失效 
#没有类似DNS的正反解，只有已知目标ip，然后查询到mac地址，但可以通过缓存查看 
VLAN：Virtual Local Area Network 
隔离广播：默认所有设备在一个大网，一台设备广播，速度更快 
安全：不同VLAN默认无法通讯 
管理：不需重新布线，秩序在交换机配置 
三层交换机是哪三层：物理层   数据链路层（mac地址转发数据帧）   网络层（ip） 
ROS：MilroTik Router OS  
IDS/IPS Intrusion Detection/Prevention System   入侵式检测/防御 系统
