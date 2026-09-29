system 
emergency mode/single user mode 
可更改root密码,可一定程度修复和恢复 
Linux默认用户已经做好了物理层面的防护,因此用户具有如此权限. 
安全性主要针对的是网络安全 
rescue mode 
需要光盘,大概率用不上. 
当signal user mode用不了了,可以尝试 
权限升阶 
vi /etc/passwd 
把user的uid改为 0就可以成为root 
搭建自己的yum仓库 
使用iso镜像作为yum源 
# cdrom--->sr0     命令lsblk会有sr0，为光驱
# 1   挂在光驱到一个挂载点
mount /dev/cdrom   /mnt/aaa -o loop 
# -o 为option   loop为循环挂载
#mount /dev/sr0   /mnt/aaa 也可以 
# 2  备份
mv /etc/yum.repops.d/*    /opt/ 
或改目录下的文件后缀 
# 3    制作自己的repo
vi   /etc/yum.repos.d/my.repo 
#注释 
[my-source] 
#注释 
name= 
baseurl=file:///mnt/aaa 
#上为下载位置，记得=file//,语法格式 
enabled=1 
gpgcheck=0 
本地BaseOS源 [CentOS8-Local-BaseOS] name=CentOS 8 - Local BaseOS baseurl=file:///mnt/BaseOS gpgcheck=0 enabled=1 gpgkey=file:///mnt/RPM-GPG-KEY-CentOS-8
#本地AppStream源（CentOS8核心应用源，必须配） [CentOS8-Local-AppStream] name=CentOS 8 - Local AppStream baseurl=file:///mnt/AppStream gpgcheck=0 enabled=1 gpgkey=file:///mnt/RPM-GPG-KEY-CentOS-8
# 4清理缓存
yum clean all 
# 5 显示本地信息
yum repolist 
# 6 安装一个试试
yum install -y net-tools 
编译安装 
配置好所需环境 
configure      ##在有configure的目录 
make                   ##在有makefile文件的目录 
make install 
network 
IP route 
ip route 
ip route add 192.168.18.0/24 dev ens33 
ip route add default dev ens33 default=0.0.0.0/0 
ip route add 192.168.20.0/24 dev ens33 
OOM   out of memory
