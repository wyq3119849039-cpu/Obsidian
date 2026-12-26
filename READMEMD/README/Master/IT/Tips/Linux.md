有的发行版在vm上开不开 
使用人工智智能给自己出题练习 
c语言中文网 
ggnp 
密码是JA11434383 
Linux distro 
# cent os  
cent os 7            更改网络源 
curl -o /etc/yum.repos.d/CentOS-Base.repo http://mirrors.aliyun.com/repo/Centos-7.repo 
这是一行   一行!!!!!! 
yum clean all 
yum makecache 
yum    repolist 
yum -y update     yum update 
pkg命令
yum install xxxx           yum -y install xxxx 自动yes 
yum remove xxxx 
yum search xxx 
# cent 8 
本地源 
lsblk 
blkid 
mount /dev/sr0 /mnt/ -o loop 
vim /etc/yum.repo.d/my.repo 
dnf/yum
vim my.repo
[Appstream] 
name=local cent 
baseurl=file:///mnt/AppStream 
gpgcheck=0 
enabled=1 
##是enabled 
[BaseOS] 
name=local cent 2 
baseurl=file:///mnt/BaseOS 
gpgcheck=0 
enabled=1 
vim /etc/fstab 
UUID=2021-11-13-01-04-26-00  /mnt                  iso9660 defaults,ro     0 0 
yum clean all 
yum repolist 
dnf repolist 
dnf makecache 
网络阿里源 
cd /etc/yum.repos.d/ 
mkdir  repo.bak  &&  mv *.repo   repo.bak
sudo curl -o CentOS-Base.repo https://mirrors.aliyun.com/repo/Centos-vault-8.5.2111.repo](https://mirrors.aliyun.com/repo/Centos-vault-8.5.2111.repo
dnf clean all  &&  dnf makecache 
##有时候需要手动分开才成立（幽默完了） 
dnf repolist 
dnf install tree 
python3 -m http.server 8080 & 
ss -luntp 
curl 192.168.1.999:8080/test 
# Debian 
apt install (application) 
arch
Yay -Syu
Yay -Ss  (appname)
Yay -S (appname) 
Fastfetch
Sudo pacman -Syu 
Sudo pacman -R xxxx 
1、换源 
（1）换国内镜像源 
sudo nano /etc/pacman.d/mirrorlist 
#清华源 
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch 
#阿里源 
Server = http://mirrors.aliyun.com/archlinux/$repo/os/$arch 
#中科大源 
Server = https://mirrors.ustc.edu.cn/archlinux/$repo/os/$arch 
最后更新一下源sudo pacman -Syyu 
（2）添加非官方源 
sudo nano /etc/pacman.conf 
[archlinuxcn] 
SigLevel = Optional TrustedOnly 
#清华源 
Server = https://mirrors.tuna.tsinghua.edu.cn/archlinuxcn/$arch 
#中科大源 
Server = https://mirrors.ustc.edu.cn/archlinuxcn/$arch 
#####阿里源
Server = https://mirrors.aliyun.com/archlinuxcn/$arch 
（3）导入 archlinuxcn key 
sudo pacman -Sy archlinuxcn-keyring 
2、安装yay  base-devel 
sudo pacman -Sy yay base-devel 
3、设置中文字体 
（1）字体安装 
sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-extra noto-fonts-emoji ttf-dejavu ttf-liberation 
（2）系统设置 
sudo nano /etc/locale.gen 
把以下内容前的#去掉 
zh_CN.UTF-8 UTF-8 
su 
locale-gen && echo 'LANG=zh_CN.UTF-8' > /etc/locale.conf 
exit 
System Settings->Region & Language->Language->Modify->Change Language->简体中文 
（3）安装自己喜欢的字体（可选） 
开始菜单->系统设置->文字和字体->字体->字体管理->安装字体文件 
选择自己喜欢的字体上传，安装为系统字体，然后重启电脑 
字体->调整所有字体->勾选“字体”，选择刚刚上传的->勾选“字体样式”，按照喜好选择粗细，最后点击“应用” 
4、安裝输入法 
###一、安装中文组件（必做） 
sudo pacman -S fcitx5-chinese-addons fcitx5-gtk fcitx5-qt fcitx5-configtool
fcitx5-chinese-addons拼音、五笔,双拼等中文引擎
- `fcitx5-gtk`/`fcitx5-qt`：让 GTK/Qt 程序正常输入 
- `fcitx5-configtool`：图形配置工具 
###二  配置文件 
sudo nano /etc/environment 
添加： 
GTK_IM_MODULE=fcitx5 
QT_IM_MODULE=fcitx5 
XMODIFIERS=@im=fcitx5 
INPUT_METHOD=fcitx5 
保存退出（Ctrl+O → 回车 → Ctrl+X） 
### 三、添加中文输入法
1. reboot，让环境变量生效 
2. 打开 **fcitx5-configtool**（或终端运行 `fcitx5-configtool`） 
3. 点左下角 **+** → 取消勾选 **Only Show Current Language** 
4. 搜索并添加：**Pinyin**（拼音）、**Wubi**（五笔）等 
### 四、切换输入法
- 默认快捷键：**Ctrl+Space**（中英文切换） 
- 切换候选：**Shift**（中英文标点）、**数字键**选词 
5、启用应用商店 
（1）Discover 
sudo pacman -S packagekit-qt6 packagekit appstream-qt appstream 
（2）pamac 
yay -Syu pamac-aur 
6、设置串口权限允许普通用户访问 
sudo usermod -a -G uucp $USER 
设定完重启电脑生效 
7、其他 
(1)终端显示异常 
sudo pacman -S ttf-dejavu 
然后在终端右上角三条横线，新建配置方案->外观->字体->选择->DejaVu Sans Mono 
(2)锁屏页面不好看 
开始菜单->系统设置->颜色和主题->登录屏幕(SDDM)->Breeze微风 
arch server 
如何用ssh连接上arch Linux 
arch默认无ssh，需要手动安装  pacman -S ssh 
检查状态：systemctl status sshd 
开启systemctl start sshd        systemctl enable sshd 
2archlinux默认无防火墙但如果安装了ufw需要关闭 
3在宿主机上ping虚拟机，在虚拟机上ping宿主机 
4检查ssh配置文件/etc/ssh/sshd_config(也许你需要安装一遍nano或vi) 
在里面允许PermitRootLogin yes 
##注意这个地方的大小写，真tm傻逼 
Password authenication 
5重服务   systemctl restart sshd 或 systemctl restart systemd-network 
pacman -S tree 
tree / -L 1       -L level     1一级目录 
less命令arch不自带,需要下载 
connect wlan 
pacman -S iwd 
systemctl enable --now iwd 
systemctl status iwd 
关闭冲突,如果打开了   system disable --now NetworkManager wpa_supplicant 
iwctl 
device list  
station wlan0 scan   ##等待几秒 
station wlan0 get-networks       #出现wlan扫描出的 
station wlan0 connect (wlan name)     #按提示输入passwd 
quit 
erro      ping不通,如出现 network is unreachable  
方案一      iwctl station wlan0 show 
能连接就pacman -S dhcpcd     后   systemctl enable --now dhcpcd  再ping 
还不行就   nano /etc/iwd/main.conf       
[General] 
EnableNetworkConfiguration=true 
[Network] 
NameResolvingService=systemd 
保存后 systemctl restart iwd      再ping 
其他细节 
手动分区需要加/     如  /boot    /var 
firewalld    -----ufw    ufw disable       uwf reload需要重载
# 傻逼Ubuntu
**01使用ls的时候目录和文件有傻逼颜色框**
```shell
ls
vim ~/.bashrc
#alias ls='ls --color=never'
source ~/.bashrc
ls
```
**傻逼软件包名安装后被改apt install ./应用程式.deb**
```shell
sudo apt install dpkg
dpkg -l | grep -i 应用程式
```
# 无敌小技巧
将当前目录分享到本地网站cd /你的目录
python3 -m http.server 8000