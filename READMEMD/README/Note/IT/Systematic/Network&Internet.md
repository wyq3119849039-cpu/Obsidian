上网基本要求
ip
submusk/submask    标识网络地址，计算ip地址属于哪个网段
gateway       路由器的ip地址，标识host的网络如何运行
DNS  
surface web
deep web
dark web
C/S     W/S     client/server       web/server
名词
Routing Table 路由表  网络的电话簿
DNS
概述
DNS：domain name system 域名ip地址互相转换
由伯克利大学进项研究发布，berkely internet name domain =bind
空间结构如下，如www.wang.edu.cn.  从后往前排序
.根域   cn顶级，一级域   subdomain剩下都是二级三级的domain
行话
root domain	.根域	全球13组
FQDN	Fully Qualified Domain Name	末尾带.    日用系统自动补充。确认全球唯一一台主机
subdomain	除了根和顶级之外，都是	
TLD 	Top-Level Domain	
zone	管辖一定范围内的dns	forward/reverse  lookup zone
dns服务器部署类型	hint  master  slave	联系根服务器，主服务器，辅服务器
SOA	Start of Authority	表示zone的主权威服务器，并配参
Authorritative Server	权威服务器	
NS	nameserver	表示哪台主机对此zone有解析权
		对slave来说，ns为主，dns为权威
		对dns client，指定的DNS server就是权威
IN	Internet	一个字段
TTL	Time to live	DNS服务器缓存生命周期
A	Address Record	将FQDN正解到IPV4
PTR	pointer Record	反解
AAAA	ipv6 address record	正解到ipv6
MX	mail exchange record	mail服务，数越小，越优先
search	声明本地DNS为指定zone	在  /etc/resolv.conf
nameserver	指定你的DNS的IP	
zone command		格式，且最大不超255个字符，区域名要唯一
serial	32bit的值，为dns修改次数	
refresh		
retry		
expire	过期	
minimun		辅助dns服务器缓存生命周期
vim /var/named/db.cc
FQDN解析方式
1静态解析方式   /etc/hosts   优先处理,直接解析，解析速度
如添加192.168.112.130 srv1        就可以ping srv1
2动态DNS   找nameserver 
缓存内优先           其次/etc/hosts       最后DNS服务器
也没有就去根服务器了
DNS服务器工作模式有二：
迭代查询：dns能处理直接返回结果，反之则指向下一个DNS查询
递归查询：默认模式，DNS提供一个最终结果，给到客户端
差别，一个一个询问和分类，一个是服务器全做了
根服务器，权威服务器
DNS协议：所使用的端口号
TCP  协议端口号53   三次握手四次挥手，
UDP 协议端口号53  先链接后确认
web server
IIS		
Tomcat		
Apache		
Lighttpd		
Google Server		
Nginx		
Weblogic		
Webshpere(IBM)		
Nginx
溯源    由俄罗斯大佬用c语言开发
名词解释 
web server    web服务器    
why nginx: 快，并发高，配置简单，扩展性强。高可靠，热部署，bsd协议
基于Nginx    OpenRestry[Nginx + Lua]   Tengine [基于nginx淘宝开发]
HTTP	Hyper Text Transfer Protocol	超文本传输协议
POP3	Post Office Protocol	
SMTP	Simple Mail Transfet Protocol	
IMAP	Internet Mail ACCess Protocol	
正向代理   client —— proxy——目标server      为client做事
反向代理   client —— 反向peoxy ——后端server    为server做事