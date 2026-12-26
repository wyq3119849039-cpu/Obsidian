1/27安装sent os 7在vmware 
虚拟机 
配置好后载入iso记得一直挂载 
网卡位置   vi /etc/sysconifg/network-scripts-xxxx 
1/28 安装cent os 7并用vi 编辑器设置网络 
vi编辑器 按a I o任意一个进入insert模式 
按esc推出insert模式，shift+：进入底部输入，wq保存退出，q！直接退出 
NETMASK=225.225.225.0 
GATEWAY=192.168.XXX.2       
切记重启服务   systemctl restart network 
reboot 
1/29   
使用Linux一定要保持备份,保持谨慎 
关闭firewall&selinux 
在seLinux中，是disabled而不是disable 
1/30 
有些时候reboot虚拟机不好使，需要物理reboot host devices 
1/feb 
/etc，我总是直接vi etc 
3/feb 
linux server不使用gui还有个原因是:图形化远程链接的带宽需求大,不稳定 
此前一直怀疑,服务器的性能远超个人电脑，为什么不图形胡操作呢 
8/feb 
查看文件时候，ls -lha，如dwrx........ 后面链接数量 
Windows是ipconfig，Linux是ifconfig 
10/feb 
当我排查了很多系统层面的问题，仍然没有搞定vi无法退出的问题。后才才意识到，键盘的；：和‘“装反了。 
结论：不要只想着软件层面的事情 
13/feb 
tar 命令的option有一个f，出现f就认为f是结尾了。。。 
当我输入 tar -cfv 后，语法认为我输入的是tar -cf v 其中v是文件名。 
tar命令在unix语法规则之前就存在了，属于历史遗留问题。因此一定要 
tar -cvf  
14/feb 
1   arm64说的x86_64架构,起源于amd率先推出的64位x86扩展指令集 
2   一些操作系统之后载入（在VMware中先配置，再挂载）iso的方法无法运行,如free bsd OS等,需要直接选择安装iso 
3    vm的ctrl+alt   强制分层出鼠标 
15/Feb 
1机构的技术和知识仍然是落后于行业的 
2今天才意识到是ai而不是aL，虽然早知道是artificial intelligence。 
3大脑处理对称但相反的概念时，非常容易失误。 在笔记“hardware的cpu”中。我把这两句话的第二句的，pn和-+都搞反了。要不是给ai过目了一边，就一直错着，而且我相信，我以后看笔记的时候，思维惯性会忽略第二句。也就是我的思路还是正确的，但文字上的错误可能一直都在 
#p接-极，n接+极后。耗尽层扩大，变为不导电
#p接+极，n接-极后。耗尽层缩小，变为导电
26/Feb 
只有tail和head才能 -f实时监控,其他的如cat,不行 
27/Feb 
文件夹赋权时候不加 -R 
mkdir 不加 -p 
cp -r只是递归，不保留权限，-a保留所有 
find -user 没有-u     touch没有-u没有-empty 
su -user环境不变  su user 环境才变 
touch log{1..100}.txt  要用{}而非[],    反面教材[log1-log50],字母才是a-e 
find fin疯了，非要find 后-exec 或|   明明可以直接rm *log    cp *log等 
查找空文件 要用find / -type f -empty 而不是只有- empty 
find / -perm 644  （find与mkdir参数不同）    mkdir -m 644    错误  mkdir -perm 644 
28/Feb 
-h显示行号 
head无法显示行号，cat可以 
查找可执行文件是  find / -perm 111   ##find总是忘记跟目录 
touch /home/1 home/2 
rm -f tmp* + *.log 
su -wang    -是-l也就是-login登录. 
03 /Mar 
TYPE=Ethernet     不是Enthernet 
4/23 
这种情况极有可能是虚拟机配置没给够，给kernel 吓着了 
4/28/2026 
ansible-playboook  erro 
ERROR! 'task' is not a valid attribute for a Play 
The error appears to be in '/root/test.yml': line 2, column 4, but may 
be elsewhere in the file depending on the exact syntax problem. 
The offending line appears to be: 
--- 
 - hosts: web 
   ^ here 
##表面上是第line 2   column 4报错（web组），实际上是配置文件的task没有加s，需要时tasks 
--- 
 - hosts: web 
   tasks: 
   - name: test 
     shell: "ip ad | grep inet" 
5/5/2026 
VMware挂载不上，那就查看网卡，光盘是否挂载上了。激活还不行就多添加几个网卡或光盘 
7/5/2026 
when you want to mount ISO           lsblk -f     sr0  ------ iso966 
infect it's fstype is iso9660       
vim /etc/fstab 
UUID=2021-11-13-01-04-26-00  /mnt                  iso9660 defaults,ro     0 0 
15/5/2026 
######erro log######## 
Jenkins吃内存，第一次我分配了888M大内存不够用.build now的话会在错误的右边有红色小标志，光标触碰（非点击）会提示报错 
Disconnected by admin-wang : Disk space is below threshold of 1.00 GiB. Only381.60 MiB out of 391.00 MiB left on /tmp. 
意为/tmp不够用，小于1024M ，解决方案：将内存拉高至2G以上 
激进的发行版会选择将/tmp放到mem当中，其文件系统为tmpfs。如arch fedora opensusu 
滚动版          传统派还是会放到disk中 
26/May/2026 
kubectl describe pod nginx 
报错原因： calico兼容性问题 
1先删除之前的calico 
2     kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml           ###测试阶段，也许需要其他版本的calico 3等待自动重启，一般时间在3分钟之内 
4kubectl describe pod nignx 
28/May/2026 
1数字看混     0和8有时候在垃圾屏幕上不是那么容易区分，遇到这两个数字考虑是不是曾经看错了 
2远程密码输入的是正确的但是仍然进不去，这时候在服务器上改一下密码，再远程登录 
29/May/2026 
1deployment/statefulset 有状态与无状态的区别：有/无 记忆 
2 deamonSet 每个节点至少有一个 
3nfs高可用 Distributed Replicated Block Device 用nfs+drbd+keepalived实现nfs的高可用 ceph+nfs 定时冷备份 
4 有时候不要用https 用http 
06/Jul               mysql切割日志 
MySQL不要搞mv的复制方法否则会因为索引文件不同步，从库会报错 
正确思路：先切出新文件，再用MySQL命令删除旧文件 
##1切出新文件 
mysql -e "FLUSH BINARY LOGS;" 
#2 删除七天前的 
mysql -e "PURGE BINARY LOGS BEFORE DATE_SUB(NOW(),INTERVAL 7 DAY)" 
慢日志方案 
#1. 停写
mysql -e "SET GLOBAL slow_query_log = OFF;" 
#2. 移走旧文件（随便移）
mv /var/log/mysql/slow.log /tmp/slow_$(date +%Y%m%d).log 
#3. 重新开写（自动生成新文件）
mysql -e "SET GLOBAL slow_query_log = ON;"
# 网络服务
## nginx
**index.html目录**
/usr/share/nginx/html/index.xml
/var/www/html/index.nginx-debian.html