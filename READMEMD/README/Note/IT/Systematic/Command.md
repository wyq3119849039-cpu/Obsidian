一切皆文件           缺点，常需要链接和挂载 
注意大小写 
文件颜色与表示   在/etc/DIR_COLORS 
白色文本 
蓝色目录 
淡蓝链接      ->   表示链接 
绿色    可执行文件 
一级目录 
bin             存放用户基础命令的二进制文件，如pwd，cd，which 
boot          boot loader 
dev           devices 
sda            第一个硬盘，sdb是第二个硬盘，sda1就是根分区，载体与被挂在对象的关系，sda2，都是分区。null空目录,或说垃圾桶，只能进不能出， 
sdab       SCSI disk b 
etc            editable txt configuration（起源不是，但现在是了） 存放系统配置 本来叫 etc，是因为它来自拉丁语 et cetera（意思是 “等等、其他项），不是 “Editable Text Configuration 
home        
lib -> usr/bin   library系统库文件 
media        挂载目录一般是媒体设备，如光盘软盘 
mnt           mount 挂载目录 
misc          挂载目录，一般是NFS服务 
opt             第三方程序的安装目录 
root 
run             存放系统运行时的数据，pid等 
sbin ->user/sbin      system binary主要安慰管理员提供command二进制文件 
temp         存放临时文件，如user都可以读写 
usr             Unix system rescuers 或software 
如/usr/local/apach。由于Linux继承了目录体系，因此这里有Unix 
var             variable存放可变数据，如log  
proc    process cpu，虚拟系统文件，内存，进程信息，不占用磁盘 
srv     service 
sys      system 虚拟文件系统， 
vender 第三方代码库或工具 
lost+found    文件系统损坏丢失后恢复用的 
swap           内存用完时，将内存中不常用的，放置到swap。只能小文件，不能大文件               开启swap在高占用的时候可能导致 i/o迸发，任务频繁就会宕机 
srv     service data 
二级目录 
usr目录 

| /usr/bin/    | 存放系统命令，普通用户和超级用户都可以执行。这些命令和系统启动无关，在单用户模式下不能执行                                                         |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| /usr/sbin/   | 存放根文件系统不必要的系统管理命令，如多数服务程序，只有 root 可以使用。                                                               |
| /usr/lib/    | 应用程序调用的函数库保存位置                                                                                        |
| /usr/XllR6/  | 图形界面系统保存位置                                                                                            |
| /usr/local/  | 手工安装的软件保存位置。我们一般建议源码包软件安装在这个位置                                                                        |
| /usr/share/  | 应用程序的资源文件保存位置，如帮助文档、说明文档和字体目录                                                                         |
| /usr/src/    | 源码包保存位置。我们手工下载的源码包和内核源码包都可以保存到这里。不过笔者更习惯把手工下载的源码包保存到 /usr/local/src/ 目录中，把内核源码保存到 /usr/src/linux/ 目录中 |
| /usr/include | C/c++等编程语言头文件的放置目录                                                                                    |
var目录 

| /var/lib/        | 程序运行中需要调用或改变的数据保存位置。如 [MySQL](https://c.biancheng.net/mysql/) 的数据库保存在 /var/lib/mysql/ 目录中 |
| ---------------- | ----------------------------------------------------------------------------------------- |
| /var/log/        | 登陆文件放置的目录，其中所包含比较重要的文件如 /var/log/messages, /var/log/wtmp 等。                               |
| /var/run/        | 一些服务和程序运行后，它们的 PID（进程 ID）保存位置                                                             |
| /var/spool/      | 里面主要都是一些临时存放，随时会被用户所调用的数据，例如 /var/spool/mail/ 存放新收到的邮件，/var/spool/cron/ 存放系统定时任务。         |
| /var/www/        | RPM 包安装的 Apache 的网页主目录                                                                    |
| /var/nis和/var/yp | NIS 服务机制所使用的目录，nis 主要记录所有网络中每一个 client 的连接信息；yp 是 linux 的 nis 服务的日志文件存放的目录                |
| /var/tmp         | 一些应用程序在安装或执行时，需要在重启后使用的某些文件，此目录能将该类文件暂时存放起来，完成后再行删除                                       |
/etc 
/etc/passwd       user account information 
![](data:image/png;base64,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)
user:x[passwd占位符]:UID:groupID:描述:~:shell environment 
/etc/shadow      Secure user account information 
/etc/sudo.conf 
/etc/sudoers 
/etc/group 
/etc/gshadow
# command
ls -l    -a     -h       ls -lah  [path]     -i显示inode节点号\ 
ls a* 列出a开头的   ls *a*    ls  ？b？？查看四位，第二位保护b 
cd . .. ~         cd - 上次上次，不是上级目录         
 cd./切换到当前目录(鸡肋)   cd ../切换至上一级目录 
pwd     ..不是文件，是上级目录print working directory 
clear 
mkdir  （-p多目录） (name)或 -（path）/(name)   如mkdir -p x/y/z 
-m 赋予权限。   
如mkdir -m 741 /home/wang/new 
权限    
r读4   w写2   x执行1    7是全部权限6,5,是4+2，4+1 
rwx                         r-x                 --x 
属主权限                属组权限         其他人的权限 
如mkdir -m 644 test 
touch 创建文本文件    如touch file{1..100}.txt  rm命令也可以   
也可以如此删除                        touch  1 2 3 4 5 6  
-a -c -d -m -t  修改文件时间的status。access，change 
rmdir 只能删空目录  -p多组目录 
rm 删除文件    -r遍历，删目录    -f  -rf     hostnamectl set-home  (name)  
bash      重新加载变量 
source  类似bash   source  /etc/profile  更新文件 
cat 查看文本内容concatenate   -n显示行数   -s合并空行 -b 不包括空行行号 
-A 就是-vet的组合,列出所有隐藏符号 
例子   cat >>test <<EOF     后输入内容    内容行   输入EOF结束后cat 
或者 cat > test <<EOF 
cat test1 test2 test3  合并文件 
tee   一边显示，一边写入   echo "nihao" | tee test.txt 
 more 查看大文本 空格向下翻页,b向上翻页,q退出 
例子more -c 10 test.txt  以10行为一页展示 
less  查看   last逐行查看   翻页退出操作和more一样 
head   默认前十行  -n  n查看前n行   -c  c字节数 
tail     同上  -f  
jobs   查后台 
fg      继续后台任务    fg 1       fg 2 
cp （-option） （源文件）（目标文件/rename）   改名或不改名移动路径  
-r可复制目录        -i 询问   -s创建软连接   -p保留属性    -u有差异则更新 
-a 等于-d -p -r    -d：不跟随符号链接。若源文件为软连接，则也是软，对hard link无效 
mv 移动  可rename  -f       -v显示动作(好多都可以)       mv test test1改名 
-i(不加也是这样)有重名文件会提示 
vi ./bashrc是-i解释,可以自己添加其他的 
巨大用vi,多样性用vim 
rename  
strings (path)     配合which查看command的 
ln （参数）(源文件)  (目标文件) 生成硬链接,改了都改,源文件删了也还在,复制关系            
-s 生成软链接,从属关系 
-f  硬链接 
diff 文件名 文件名                对比文本内容  c/d 5  change/delete line5 
tree    -L 层级 
file (文件名)         小知识socket套阶文件   blk块设备文件 
stat (文件名)       查状态        inode      i节点号 
| 输出至屏幕 |     |     |     |
| ----- | --- | --- | --- |
echo    表示 
echo $   变量 
echo $?  判断上一个命令的返回码,成功是0失败是非零,1是一般执行错误,2是语法错误或严重错误 
echo $$ 判断shell的pid,或者是bash shell 
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||| 
cut   -d指定分界符   -f取第几位       
ip a s ens33 | grep "inet" | cut -d " " -f 6 | cut -d "/" -f 1    
sort 排序功能 默认a-b   -r是降序 z-a  -k 2是第二列 0-1排序 -k2.2第二列第二个字符排序   -n按数值排序     -u去重      
例子 sort -k 3 -n -t ":" /etc/passwd   -t ":"以:为分界符   
wc -l lines   -c bytes   -L max-line    -W words 
uniq 去重  不连续则不认为是重复的行 
-c      -u不显示重复行     -d只显示重复 
tee 读取标准输入的数据,并输出为文件   ip ad s ens33 | tee -a >test.txt 
who | tee file.txt  覆盖            pwd | tee -a file.txt  (-a 追加) 
dd if=输入源 of=输出目标 [其他参数]  
## archive compress      打包归档  压缩   备份
tar  -（option） （打包后的filename）（源file/directory） 源文件在后 
-c多个文件/目录  -A追加其他tar中文件  -f指定扩展名  -v  例子tar -cvf hello.tar 1 2 
-z 格式tar.gz   -j压缩格式tar.bz2 -r追加文件   -p保留属性 
例子  tar -zcvf test.tar.gz /home    tar -jcvf test.tar.gz /home 
tar -cvf test.tar test1 test2 test3 test4 
例子  tar -tvf backup.tar 查看 -t list列出 -v显示详细信息   -f指定文件    
解包tar -xvf (file)   -x解包 -t查看不解/打包 -C指定目录（大写）  
指定目录  tar -xvf file.tar -C /home/wang 
查看 tar -tvf (file)   
###必须是 -cvf而不是cfv,f为命名,必须放到结尾 
-cvf   -tvf   -Avf   -rvf   -xvf          
| 后缀参数          | 在后面的 | 一定在后面 |
| ------------- | ---- | ----- |
| --remove-file |      |       |
| --get test1   |      |       |
| --delete      |      |       |
tar -f test.tar --delete test1 
一      zip/unzip 
zip -(option) 压缩包名  源文件/目录    ##手动指定压缩后包名,注意写好扩展名 
| -r      |               |
| ------- | ------------- |
| -m      |               |
| -v      |               |
| -q      | 不显示过程         |
| -number | 1~9压缩级别,1快,9小 |
| -u      | 添加新文件         |
unzip -(option) filename 
| -d        | 目录下                 |
| --------- | ------------------- |
| -n        | 不覆盖已存在的文件           |
| -o        | 覆盖并不需二次确认           |
| -v        | 查看属性信息              |
| -t        | 测试有无损坏,不解压          |
| -x   文件列表 | 解压文件,但不包含文件列表中的指定文件 |
### yum install zip后发现unzip :command not found.unzip也需要再install一遍
例子   unzip -d /home/wang test.zip   -d后接解压目录 
二     gzip/gunzip 
gzip只能压缩文件,不能压缩目录/即便选择目录,也只能压缩目录内的文件 
gzip -(opotion) 源文件 
| -c      | 将压缩数据输出到标准输出中,并保留源文件   |
| ------- | ---------------------- |
| -d      | 对压缩文件进行压缩              |
| -r      | 递归压缩目录的文件，只是文件，不是目录    |
| -v      |                        |
| -I      | 列出压缩后的属性,如大小,源文件大小,压缩比 |
| -number | 压缩等级 1块 9小 默认是6        |
| -t      | test压缩完整性              |
gzip  （file.tar） 压缩tar文件后为file.tar.gz 
gzip test            ls -l test 源文件消失,生成test.gz 
gzip -c test >test.gz    保留源文件 
gunzip -d test.gz      
zcat    查看gzip的压缩文件 
gunzip 
gunzip -(option) file 
| -r  |       |
| --- | ----- |
| -c  |       |
| -f  | force |
| -I  | 列出内容  |
| -v  |       |
| -t  | test  |
例子    gunzip -r /home/wang/     目录下的,不是目录本身 
##压缩纯文本    zcat test 
三    bzip2/bunzip2 
重申:只能对file压缩/解压缩, 对directory只能是目录下的文件压缩/解压缩 
据说算法先进,压缩比强.     文件格式为tar.bz2 
bzip2 -(option) filename 
| -d      | 解压缩后给源文件加后缀.bz2 |
| ------- | --------------- |
| -k      | 压缩/解压缩后保留源文件    |
| -f      | 强制覆盖同名文件        |
| -t      |                 |
| -v      |                 |
| -number | 1~9             |
##没有 -r目录 
bzip2 -k anaconda-ks.cfg 
四    xz/unxz        .tar.xz 
xz 
unxz 
五      combo连招 
tar cvfz etc.tar.gz  /etc/   ##加了-不成功，所以去掉了-.非要加-，f记得把f放到最后 
tar xvfz etc.tar.gz  -C ./ 
调用bz      tar cvfj etc.tar.bz2  /etc/  
调用xz      tar cvfJ 
组合起来的包      tar.gz=tgz     tar.bz=tbz    tar.xz=txz
## 包管理
| 源码包  | 需编译器翻译为二进制语言         |
| ---- | -------------------- |
| 二进制包 | Linux默认的安装包如RPM，DPKG |
基于本地    私有仓库/镜像 
基于网络    官方仓库/第三方包管理工具 
1   rpm软件包，rpm结尾的包   red hat package manager,对环境依赖大 
| rpm -ivh xxxx.rpm （完整包名） | install verbose详细信息  hash打印#显示进度 |
| ------------------------ | -------------------------------- |
| rpm -uvh xxxx.rpm        | upgrade                          |
| rpm -e xxxx              | uninstall,erase                  |
| rpm -q xxx               | query 查询   包名，已安装的包名，而不是全名       |
| rpm -ql xxx              |                                  |
-qa查询所有。   -qR查询依赖 
redis-6.2.20-el9_7.x86_64.rpm          
redis 6.2版本 20次发行次数 el9_7 为rehl/cent（发行商）第七次小更新 
# src.rpm为源代码包，需要编译器编译后生成rpm包
神秘网站    rpmfind.net      pkgs.org 
数字验证签名可以删除 
以下为RPM包默认的路径 
| Directory      | mean           |
| -------------- | -------------- |
| /etc/          | 配置             |
| /usr/bin/      | 可执行command安装目录 |
| /usr/lib       | 程序的函数库保存位置     |
| /usr/share/doc | 基本的软件使用手册位置    |
| /usr/share/man | man手册          |
2  在线安装    yum/dnf/yuy/pacman/apt/pkg    自动安装环境依赖 
yum    yellow dog Updater modified基于rpm的包管理工具  C/S客户端/服务器架构 
yum (action) (package1) (package2)     ##action: install remoove search 
| yum install (package)                          |                                                        |
| ---------------------------------------------- | ------------------------------------------------------ |
| yum groups install <br><br>"Development Tools" |                                                        |
| yum install --nogpgcheck                       | 忽略gpg check                                            |
| yum update/upgrade                             | upgdate不删除旧包，可backroll，update删除                        |
| yum info (package)                             |                                                        |
| yum list                                       |                                                        |
| yum search mysql                               | 列出相关包，包名，包别名，包描述，功能文件，依赖                               |
| yum install --downonly --downonly=/mnt  httpd  | only download                                          |
| yum remove (package) -y                        |                                                        |
| yum provides   [package]                       | 查找属于哪个包， yum provides ifconfig     <br><br>回复net-tools |
3本地镜像位置    
[databse name] 
name= 
baseurl=         http://    ftp://    file://     ##网络2和一个本地路径 
gpgcheck=    0/1      ##md5验证 
enabled=   0/1      ##默认开启 
  cent7  /etc/yum.repos.d/*.repoi 
Ubuntu为  apt   dpkg  
4源码编译安装 
./configure             make                make install 
5二进制安装 解压    dnf，yam等   rpm -ivh mysql.rpm         dpkg -i mysql.deb  
##严格来说只有二进制和源码编译   
## 本地备份
三种本地方案 
| 完整备份 |                               | 完毕后会打标签                                    |
| ---- | ----------------------------- | ------------------------------------------ |
| 差异备份 | 备份修改过的，每个时间段都会连续备份，day1  day2 | 恢复需要第一次完整备份+相应时间的差异备份                      |
| 增量备份 | 只备份被修改的                       | 上一次完整备份+所有增量备份 <br><br>一但其中一个增量备份损坏，恢复就会失败 |
备份dump    dumo (option)  (nwe filename) (file)  
apt install dump 
option    备份层级0~9         默认为目录  /etc/dumoupdates 
| 0   | 完整备份                                                           |
| --- | -------------------------------------------------------------- |
| 1~9 | 增量备份层级                                                         |
| -b  | 区块大小kb                                                         |
| -B  | 块数目                                                            |
| -c  | tape备份容量和密度  <br><br>-c 是 dump 的一个历史遗留选项，本来为 cartridge tape 优化 |
| -f  | 指定备份设备                                                         |
| -u  | 备份后将时间，层级，全部记录在/etc/dumoupdates                                |
| -w  | 显示需要备份文件及最后一次备份的层级                                             |
dump -0uf ./boot.bak   /boot 
dump -1uf ./boot-1.bak 
restore  
| -f  | 指定介质        |       |
| --- | ----------- | ----- |
| -t  | 指定介质中的文件    | -tf查看 |
| -r  | 指定还原操作      |       |
| -x  | 提取备份中的指定文件  | -xf   |
| -i  | 还原的时候采用交互模式 |       |
| -v  | 显示动作        |       |
restore -tf  ./boot.bak 
restore -xf ./boot.bak          电脑请求 输入1后 输入n 
## find
find (路径) (选项参数) (表达式)     支持正则表达式*,?         
-name      
-type   d目录    l软链接文件link     b块设备文件    s  socket    f常规      
例子find / -name pa* | wc -L               find /dev -type b 
SSL (secure socket layer)安全套阶字层,加密协议里的内容 
-size      c  k   m   g不加后缀默认是块           分了八个块 
 +20c 或-50c 就是大于和小于, 
例子find / -size +500c      find / -size +100c -size  -100c 
-empty 查看空文件字节数为0 
-user (属主) 
-group (属组) 
文件描述 
| 0   | Stand Input---->键盘鼠标     |
| --- | ------------------------ |
| 1   | Stand output---->屏幕中输出   |
| 2   | Stand error--->屏幕输出的错误信息 |
#####例子  find / -nouser 2>/dev/null 丢进垃圾桶里面 
2>/dev/null     没有空格,没有空格 
### -nogroup  -user等
例子  find /var -type f -exec wc -l {} 
find /var/ -type f 2>dev/null 
-uid       find / -uid 200 
-gid       gropu id 查找指定id的目录 
-amin n        查找n分钟前access          +10(之前)   或-10(之内) 
-cmin n        查找n分钟前状态change的文件 
-mmin n         modify调整 
-atime n         n天前访问过的文件 
-ctime  n 
-mtime n 
-used   n                find / -used +1 一天前使用过的 
-perm  n             权限 
-fstype  (文件系统类型)      查找指定文件系统类型文件ext4  swap  xfs 
! -fstype ext4 非ext4 
-exec (command) {} (目录) \;         find ./ "*.txt" -exec cp {} ./ \; 
例子find ./ -name "*.txt" -exec rm -rf {} \; 
-xrags  rm -rf  
-ok (command) {} \;    参数条件，删除会询问，优先级比rf还要高 
例子find ./ -name "*.txt" -exec rm -rf {} \; 
{}  find命令的特殊语法，为-exec提供占位符    ./当前目录，也可以别的   \;结束符，find规定的，在shell中；就是结束，此在的\为转义。如果不加\就会命令结束，而不会传递给find。 
使用find 后加 | 符,就在 | 后加上 xargs      
如find ./ -nmae "*.html "| xargs ls -l 
-link n    查找n个硬链接的文件数    -links 2  
-num n   查找指定inode节点号     inode在系统化haedware-机械硬盘 
-inum n同上   不同distro区别 
-delete 内置删除command 
当find找不到相应文件时,会把范围内所有文件都列出来 
find本身就是递归了 
## 三贱客
grep   egrep 会筛选行 sed 会替换行 awk 会按列取数据 
grep - (option)（content） （path）   egrep 
name:  global regular expressions print 
| -i        | 忽略大小写              |
| --------- | ------------------ |
| -r        | 遍历,后面加带/的目录,一定要加-r |
| -l        | 列出文件名              |
| -B 3      | 显示grep处的前三行        |
| -A 3      | grep出的下三行          |
| -C 3      | 上下各三行              |
| -c        | 统计行号               |
| -n        | 包含匹配项的行与行号         |
| -v        | 反取，不匹配，排除          |
| -w        | 把表达式当中完整单字符搜索      |
| -E/-egrep | enhance version    |
案例     
ps -ef | grep ssh 
grep "inet" ./test 
grep "^port"   ./test      以port为开头的 
grep -v ^# /etc/selinux   展示非注释行 
grep -irl wang /etc/ 
grep -v ^$ /etc/selinux/config 
ip ad s ens33 | grep inet | grep 192 
ip a s ens33 | grep inet | grep '[0-9]{3}.[0-9]{3}.[0-9]{2}.[0-9]{2,}'  
grep /$    以/作为结尾的 
sed     
对文本进行 替换 插入 删除 追加 的命令，流编辑器 
流 一次读取一行 读完全文后进行输出  在内存进行，         
patten    是sed的匹配规则，先匹配后才会执行 
支持正则表达式 
第一行先读取，再输出   所以会出现两次，此为流 
sed -(option) 's / / / g' (path/file) 
| p          | print                                                       | 's/root/wang/p'                                                                                                                 |
| ---------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| s          | substitude                                                  |                                                                                                                                 |
| g          | global 全局                                                   |                                                                                                                                 |
| -n         | 只显示处理过的                                                     | sed -n                                                                                                                          |
| d          | delete                                                      | sed '3.$d' test 删3-最后一行                                                                                                         |
| -i         | 在硬盘中写入替换，慎用                                                 | sed -i '/root/d' ./passwd                                                                                                       |
| c\         | 指定行做替换,不加数字全行替换                                             | sed -i '8c\ <br><br>wang' test                                                                                                  |
| a\         | 指定下一行插入，不加数字每一行都插入 <br><br>##只能一行输入内容 <br><br>多行要用  \ 符号做结尾 | sed '1a\ <br><br>>this is an appended line.' test.txt <br><br>插入到第一行                                                            |
| i\         | 指定上一行插入                                                     | sed '1i\ <br><br>this is one line of new text.' test                                                                            |
| -e         | 多次处理多个功能                                                    |                                                                                                                                 |
| w filename | 把文件的所选内容放到filename中                                         | sed '1,2w test1' test                                                                                                           |
| y          | 处理单词   长度必须一样 <br><br>如root可替换wang，但不能是at 替换root            | sed 'y/root/wang/' test                                                                                                         |
| q          | 执行nq次后停止                                                    | sed '2q' test或者 <br><br>sed '/number 1/{ s/number 1/number 0/;q; }' test.txt <br><br>This is line number 0.只执行了一次就退出，没有q会执行套娃两次 |
{}后需要一个;分隔符，q后可以不写，如果两个参数就要g;p了 
示例 
sed 's/root/wang/2' test.txt  替换第二次出现过的root 
sed 's/root/wang/p' test   只输出修改过的行 
sed '/1/,/3/d' test  删除1-3行号,注意是行号,不是行. 
只对第三行修改  sed '3s/root/wang/' test 
sed 's/\/bin\/bash\/csh/' /etc/passwd 
sed 's/root/wang/w wang.txt' test 
sed  -i '/mysqul/d' /etc/passwd 
sed -i s/sync/test/g ./passwd 
sed -e '1,3d' -e 's/halt/snow/gp' ./test.txt 
head /etc/passwd | ssed -n '/root/p' 
""  与''的用法   简约技法: ""带变量,其他都用'' 
sed '/^root//' ./test.txt只有第一个和最后一个换为了空 
sed '/^root//g' ./test.txt 全局换为空 
sed '/^#//g' /test/txt        sed '/^#//g' ./test.txt 
sed -n 's/root/wang/g;p' test  
##只打印出修改的行,gp在测试中可组合使用，多加了-i反而不显示 
sed - i 's/SELINUX=enforcing/SELINUX=disabled/g /etc/selinux/config 
sed -n '10,20p' test >> test1 追加到文件末尾 
多个command   sed '   {};' test 
sed '/wang/s/bash/csh/' /etc/passwd    其中的wang是匹配规则，该command目的是把wang的bash替换为csh，也就是更改用户的shell。   
富豪定律     sed '/root/a zhangfuhao' test     直接替换了,aci都可以 
awk   处理列 GNU/awk   三个人名首字母 
逐行扫描处理,匹配成功则输出.反之不做处理 
awk -(option) 'action' filename awk --version  
制表符  \t   大空格 
\n   下一行 
awk '{print $2}' test 
$0 代表整个文本行； 
$1 代表文本行中的第 1 个数据字段； 
$2 代表文本行中的第 2 个数据字段； 
$n 代表文本行中的第 n 个数据字段。 
$NF 最后一个字段 
加文字   awk  '{print   "我是"$2,$1"你好啊"}' test     中间用,号隔开 
awk '/^root/' ./test.txt     显示以root开头的行 
head /etc/passwd | awk '/root/' 
awk '/^$/' test    /^$/是匹配空白行 
echo "my name is wang" | awk '{$4=root;print $0}'  #{}内俩命令用;隔开 
awk 'NR==8' ./test.txt    显示第八行nubmer of record 记录默认是行 
## =是赋值运算,左边值存到右边变量  ==是比较(相等运算)判断左右相等
awk 'NR>=3 && NR<=8' ./test.txt  # 输出第3到8行 
ip ad s ens33 | awk '/inet/ {print $2}'    打印包含inet第二列 
ip ad s ens33 | grep -E '(link/ether | inet)' | awk 'NR==1{print "mac地址是"$2} NR==2 {print "ip地址是g"$2}'      下图为前提,link/ether 或 inet 
ip ad s ens33 | grep "inet" | awk '{print $1,$NF "\tCentos7"}' 
## $NF 是Number of fields
不加参数默认以空格为分界符 
awk -F ":"    以: 为分界符 
| column -t 对齐用 
| column -t | sort 按照abcd排序    sort是z-a    
awk -F ":" '{print $1,$5}' /etc/passwd | cloumn -t 
awk -F ":" '{print NR,$1,$5}' /etc/passwd        ##两种$1,$5,带不带NR都可以 
组合技 
grep "success" test | awk '{print $4}'
## editor
vi   vim   emacs    pico   nano           
vi最初为unix内置   vim  为vi improved  99.999%兼容vi 
调用接口普遍,具备编辑程序能力  
------------- 
vim (path) (path2) (path3) 
vim/vi/nano +(number) (path)   ##切记是+而不是- 
vim -R  (path)              
##normal mode is command mode       aoi    ESC 
##visual mode                         shit+:      ESC            
hjkl   为移动方式 ###必须小写的 
G 移动到末尾     number G   移动到指定行 
gg移动到首部    number gg 移动到指定行 
$   shit+4    光标所在行的行尾 
0 或^               光标所在行的行首 
w    按word依次向后移动 
b       按word依次向前移动 
)      shift+0      按  .   向后移动,跨行的句子                                                                                                                                                                                                                                                                               
(      同上向前 
}     下一个段落 
{     上一个段落 
]    长按到末尾 
pageup    pagedown        shit + ↑     shift+↓      
H    当前屏幕的最上行 
M   当前屏幕中间行 
L      当前屏幕最下行 
zz    将光标所在行放到屏幕中心 
ZZ    退出 
x/delete     删除光标所在位置后字符 
X大写               删除光标前的字符 
D              删除光标所在位置后的所有内容 
dd           删除光标所在行 
dw      删除后一个单词 
db       删除后一个单词 
dG     删除所在行至末尾所有内容 
dgg     删除所在行至行头所有内容 
dk      删除上一行 
dj     删除下一行 
u          点按恢复一步,长按逐步恢复至完全 
U      一行一行的撤回 
ctrl + r   取消撤回的内容 
ctrl + g 显示所编辑的文件信息在 
.      重复执行上一次command 
g~   大小写转换 
J      与下一行合并 
yy    复制所在行 
yw   复制所在单词 
P大      光标上一行paste粘贴 
p小     在下一行粘贴 
v   后下面有visual当光标用    y复制   p粘贴 
V   以行为单位 
Insert Mode 
a    在光标后插入 
A    光标所在行末尾 
i     光标所在位置 
I     光标所在行首 
o    光标所在下一行 
O    光标所在上一行  
#### Visual mode
以下都是：后的command 
w 
q 
w! 
q! 
wq 
wq! 
w  /home/wang/test另存为 
x      设置passwd 
x! 
ZZ  直接退出 
e /etc/passwd   打开文件 
/root   查找root    回车定位后     n下一个 N 上一个 
--------- 
set number 临时行号 
set nonu  取消行号 
(number)d    (number),(number)d 
1,5 /home/test.txt 保存文件1-5行到 
next 或输入文件名    前置条件 vim (path1) (path2) (path3) 
(number)next   第n个文件 
previous   上一文件 
last下一文件 
first   前一文件 
ls 
split <filename> 将屏幕分成上下,加入新文件 
vsplit  屏幕左右分屏, 
ctrl + w 切换Windows 
用不上 可了解  map 快捷键 执行命令     map^P |#<Esc>  
其中^P为ctrl+P ，用的时候按ctrl+v+P 
1,10s/^root/wang/g 
1,10s/^#//g   把1~10行的注释行的#删掉（替换为空即为删除） 
1,10s/^/\/\//g   1~行的行首加 //     以空为首的1~5行，就是1~5行 
--------------- 
格式:   范围 command/字符/替换/参数 
范围 : %   全局查找     $文件最后一行  . 当前   1,50一到五十行 
command:              s  subsitute替换 
option: 
| g   | global    |
| --- | --------- |
| c   | 替换询问      |
| i   | 忽略大小写     |
| I   | 不忽略大小写    |
| s   | subsitute |
例子 set ic 
## set noi 也可以恢复不忽略大小写
s/root/wang/g  将当前行的root更改为wang 
% s/^root/user/g    全局查找以root为全局,并用user替换 
### ^   shift+6    以开头
% s/nologin$/test/g        ## 以*$为结束做替换 
间隔符号$*&/等都可以，只要不冲突 
s/\/var\/ftp/home\//g 
%d     ##删除全部 
额外内容 
#/test 搜索内容    回车跳跃到此 
 ###在visual模式输入Linux command   
按esc后两下！!下面会出现：.!后输入date，cal等 
直接在：后面输入  如 .! cal    个人在Debian上直接！command就可以 
vim配置文件  .vimc     系统路径 etc/.vimrc 用户路径 ~/.vimrc 
用户路径权限大于系统路径，启动时候会挂载用户配置 
## permission
sudo       配置文件/etc/sudo.conf      改权则修改配置文件/etc/sudoser 
编辑sudoser     单用户wang     ALL=(ALL)    ALL     组wheel  ALL=(ALL)    ALL    
sudo usermod -g wheel wang101     改组 
chown (-R) (用户名) (目标文件路径) 
chmod (who) (+/-/=) (mode) (filename)     
例子 
chown root:wang ~/test 
chmod u+r,g-w,o-x test     chmod u=7,g=4,o= test   注，不要写=0 
chgrp           chgrp wang ./test     
chown  root:   改主    chown  ：root则是改组 
chomod  762 test 
umask 显示文件模式掩码   root和system是0022   普通用户为002 
777-022  =root                777-002   =755 普通用户    
特殊权限 
SUID 
chmod u+s  test  其他用户使用的时候是以属主权限执行的     
chmod u+X  test  给执行权限 
SGID 
chmod g+s test     给目录赋权后，目录下所有都会一样的权限 
需要给用户加到改组之下 
sticky粘滞位  只有属主和root可删除目录及下的内容  chmod o+t test   
#至少有执行权才能使用执行权 
### 下图test为file   aaa为directory
SUID =4     SGID =2   STicky =1 
ACL     access control list 
getfacl   [filename]                get file access control list      
setfacl -m u:wang:r test       ##增加u的read权   然后getfacl test查看 
setfacl -m g:wang:rwx test    
seetfacl -x u:wang test                ##移除用户的权限 
setfacl -b test                              ##移除该文件所有的acl权限 
## system and help
who 
w 
useradd/adduser      
-u (uid) (name)     -g(group)   -G (group)附加组   -d (~目录)    -r系统用户 
-s指定用户使用shell,如不则默认,shell,bash,sh,dash,zsh,ksh等都是 
useradd -s /sbin(一作bin)/nologin(#一作false) wang02    无法登录bash 
例子useradd -u 114514 tiansuoyuanerhao     
注:用户可以在/etc/default/useradd可以改一些 
usermod -aG root wang      #-a追加，-G指定附加组  -s   -L lock   -U unlock    -u uid 
usermod -aG sudo,docker wang     usermod -s /bin/bash wang   可登录bash 
groupadd -(groupname) (group) 
usermod -g (主组) (user) 
userdel (username)     -r 删~目录等内容 
groupdel  
groups [username]   ##check g&G 
id (user) 
whomi 
uname  -a   display kernel information 
exit 
su -  (user)    环境变量    用这个,权限管理思路清晰su - 是root 
su (user)       环境不变量,只换了个用户名,但其他还在 
su -c (command) (user)      指定用户环境执行 
su -切为root用户 
passwd             passwd (user) 
passwd -l (username) lock密码    -u    unlocking 
alias给命令定义别名     如alias rm=niubi 
type （command）判断command的类型 
date -s "2026-02-25 15:31:00" 
timezonectl set-timezone Asia/Hong_Kong 
timedatectl set-ntp true 
cal 
date 
file   test   查看 
systemctl     check system 
hostname  wang    临时修改以wang为hostname 
hostnamectl set-hostname (newname) 
hostnamectl   查看信息 
init    0 poweroff      6 reboot       0 关、1 修、3 服、5 图、6 重启 
| 0   | reboot                          |
| --- | ------------------------------- |
| 1   | 单用户                             |
| 2   | 多用户无网络                          |
| 3   | 多用户有网络  或command line interface |
| 4   | 可自定义选择                          |
| 5   | GUI多用户                          |
| 6   | reboot                          |
poweroff 
reboot 
shutdown 
shutdown -c 
shutdown now好用 
shutdown -r now 
halt   停止系统   -p停止系统并关闭电源   -w   在wtmp 做记录但不真关机 
time command    执行花费时间如  time cp -Rp /etc   /home/wang 
df      -h  usage of disks space usage
du     -sh  directories and files  
free -[options]   free memory of memory     buff缓冲cache缓存 
lsmem        
lscpu 
lsblk 
fdisk 
lspci          check mother board intetface  PCI是主板和外界总线连接的协议接口 
Peripheral Component Interconnect（外设组件互连标准） 
cat /proc/meminfo     cpuinfo 
ps -ef   lists currently process    截取当前的结果 
ps -aux    all    user       x(all tty[terminal like])不以终端区分 
top       real-time of process    可以输入command    按大P按cpu占用排序  
k杀死   l查找 
htop 
lsof   list open files    it needs to install lsof   lsof -i:22查看22端口  h进入帮助 
-i   为查看ipv5/6的文件，确切的说并非是端口 
ss                 -luntp 
| l   | --listening     display listening sockets                                            |            |
| --- | ------------------------------------------------------------------------------------ | ---------- |
| u   | --numeric       don't resolve service names                                          |            |
| n   | --udp           display only UDP sockets <br><br>UDP (User Datagram Protocol)        | udp不需要对方确认 |
| t   | --tcp           display only TCP sockets <br><br>TCP (Transmission Control Protocol) | tcp很安全，需确认 |
| p   | --processes     show process using socket                                            |            |
| v   | --version       output version information                                           |            |
uptime 
w     check cpu and login user 
kill -2/9/15 (process id)    
killall  -2/9/15 (processname)  ###install application {install psmisc}       
pkill -2/9/15 (processname) or (pid)    pikill -u [uid] 
pgrep (processname) 
which (command) 
ping -c 5 192.168......     ping5此 
man (command)          按/进入关键词搜索 
(command) -help    帮助手册内   [为可选]   {必选} 
info （command） 
 compgen -c a     关于a的command 
(command) --color=auto 
history 
systemctl     stop/restart/reload/enable/disable/status   xxxx 
firewalld      firewadd/uf 
systemctl   start/stop/disable/enable    firewalld 
firewall-cmd --permanent --add-port=80/tcp 
ufw status/disable  
iptables -L -n -v 
## network
nmcli        nmcli device show ens33      nmcli connection up/down ens33 
nmtui 
ip ad 
ip route      
ifconfig       it needs install net-tools 
ifdown ens33       ifup ens33        （or another network card name）        
netstat      -r  routing table     -luntp 
wget [download link]        it needs install 
curl  clinet for url[uniform resource locator] 
## DSIK
分区--file system----mount，umount----永久mount 
lsblk 
blkid 
fldisk        只能2t以内 
| fdisk -l   -f            | 磁盘详细信息 |
| ------------------------ | ------ |
| fdisk /dev/sdb           |        |
| fdisk [option]  diskpath |        |
  a   toggle a bootable flag 
   b   edit bsd disklabel 
   c   toggle the dos compatibility flag 
   d   delete a partition 
   g   create a new empty GPT partition table 
   G   create an IRIX (SGI) partition table 
   l   list known partition types 
   m   print this menu 
   n   add a new partition 
   o   create a new empty DOS partition table 
   p   print the partition table 
   q   quit without saving changes 
   s   create a new empty Sun disklabel 
   t   change a partition's system id 
   u   change display/entry units 
   v   verify the partition table 
   w   write table to disk and exit 
   x   extra functionality (experts only) 
   n    p/e     nubmer   默认  nG   p    w  
##primary partition四个主分区表项，extend占一个主分区表项 
fdisk用的MRB分区，只能四个主分区+额外扩展分区 BJRU5ErkJggg==)
fdisk   -l   /dev/sdb 
lsblk 
之后可接入下面的永久挂在部分 
cfdisk  TUI（Text-based User Interface) 
parted      ##直接操作，不在内存中。无反悔机会 需下载parted 
早期cfdisk不支持gpt分区,只能用parted 
主流两种分区分区表 MBR&GPT 现在用GPT的多 
## file system
mkfs -t (文件系统) (磁盘分区/dev/sd?n)                #制作文件系统(格式化) 
mkfs.(file system) (/dev/sd?n             mkfs. ext4 /dev/sdb 
mkswap /dev/sd?n               如mkswap /dev/sdb2 
mount (分区) (挂载点/mnt)            df -Th查看信息      mount需要分区且有filesystem 
#临时mount,reboot取消  如mount /dev/sd2 或/mnt/aaa 会覆盖,注意目录 
umount (分区)  或  (挂载点)   #当时不要在mnt目录unmount 
moount /dev/sdb2/ /mnt/aaa 
永久挂载路径    /etc/fstab 
vim /etc/fstab       把之前blkid的UUID复制上去 
这时候不会挂载,需要二次挂载或者reboot 
uuid         路径        类型     权限自动          0/1,0/1 是备份检测的开关 
或者如下方法 
/dev/vdb1          /test ext4     defaults   0 0 
测试    mount -a
## 创建LVM步骤       缩扩容
##每个pp-physcial partition为32M      这里的pp类似于PE，是最小寻址单元，不过Linux是pe。pp一般在unix上出现，如AIX      真正的物理磁盘最小存储单元是sector扇区 
## vgdisplay   的PE大小为4M一个单位   physcial extent
## 
LVM 精简池（thin pool）池内最小分配 / 寻址单元 = CE（Container Extent） 
lsblk-f     可查看磁盘类型等 
对pv  vg的扩容 
一       pv 
pacman/yum/apt        install lvm2  安装lvm2 
pvcreate /dev/sd[b-f]     ##创建 
pvs   或  pvdisplay     或pvdisplay /dev/sdb      ##查看 
pvremove   /dev/sd[b-f] 
二        vg 
vgcreate vg-wang /dev/sd[b-f] 
vgs      vgdisplay         
vgremove  vg-wang 
vgextend vg-wang /dev/sde /dev/sdf 
三        LV 
lvcreate -L (size) -n (lv_name)    (vg_name)     
lvcreate -L 10G -n wanglv wangvg 
lvs        lvdisplay       #  LE类似PE 
lvremove  
刷新   xfs为 xfs_growfs     ext系列  resize2fs 
扩容  lvextend -L +5G  /dev/wangvg/wanglv   ## -f强制   -r rsizefs 
缩容  lvreduce -L -3G  /dev/wangvg/wanglv 缩容不如重装 
四       system files 
mkfs.ext4 /dev/vg-wang/lv-wang/     mkfs -t ext4 /dev.......... 
mount /dev/vg-wang/lv-wang    /mnt/aaa 
vim /etc/fstab           #永久挂载 
LVM快照snapshot 
lvcreate -L 1024M -S -n snapshot-lv-wang /dev/wangvg/wanglv   
#-L size   -N name  -s snapshot  -n snapshot's name 
lvs -a         #Attr列s为有快照    o表示使用快照 
恢复快照 lvconvert  --merge   /dev/vg-wang/snapshot-lv-wang 
创建条带化LV 
lvcreate -I 50% -i 2 -I 64 -n (lv_name)  (vg_name) 
## -L 容量   -I 容量%  -i 几块磁盘  -I 以64kb为一个碎片
创建镜像型LV 
lvcreate -L 10G -m1 -n (lv_name) (vg_name) 
watch lvs 
## 软件及服务器交互
ssh @root192.168.112.134 
ssh wang@locolhost    ##转译为了loop back地址，127.0.0.1 
scp secure copy        scp (filename) user@(ip ad)：（path） 
example: scp ./test.tar wang@192.168.112.134:  不加用户默认接受方当前user 
获取scp wang@192.168.112.134 /home/wang/test.tar  ./ 
rsync 远程同步    都需要installed rsync 
example   rsync -r root@192.168.112.134 /home/wang    /root   同步到当前目录 
rsync -r /opt/ root@192.168.1112.115 /opt/     推送数据 
wget  [download web] 
curl     txt版本浏览器 
tcpdump抓包   tcpdump -i any  -nn   参数 -i网卡  -nn不解析域名，端口   -w保存到目录  -c抓到多少后停止 
定时任务 
crotab   -e 编辑当前用户定时任务   -l 查看    -r 删除  语法：分 时 日 月 周   命令 
| 每分钟执行     | * * * * * bash /opt/test.sh                      |
| --------- | ------------------------------------------------ |
| 每天02:30执行 | 30 2 * * * * bash /root/test.sh       时：按照24小时格式 |
at只执行一次  首先启动  ststemctl enable atd/at     有的还需要手动安装     
at案例     bash /opt/root   |  at  02:30 
## 杂项
xrags 把标准输入的内容，转换成命令行参数，传给后面的命令执行 
ip ad s ens33 
Regular Exoressions 正则表达式 
| ^      | 以*后为开头的行            | ^* 以*开头                       |
| ------ | ------------------- | ----------------------------- |
| $      | 以*结尾的行              | *$ 以*结束                       |
| .      | 匹配任意一个字符            |                               |
| \      | 特殊字符转义为普通字          |                               |
| [xyz]  | 包含括号中的至少其中一个        | grep [a-Z]i /    grep^[abc] / |
| [^abd] | 不匹配abc              |                               |
| {n}    | 匹配n词     {n.}匹配n+次数 | {n,.m}匹配n~m次                  |
| [a-Z]  | 匹配所有字母大小写           |                               |
| *      |                     |                               |
| \|     | 或关系                 |                               |
使用正则的时候，使用 ‘‘单引号。有变量用“” 
 通配符需要加上\     然后\*    \+     \{     |/   \) 
## 快捷操作
ctrl+l清理 
ctrl +c 取消          ctrl + z 丢后台 
ctrl +r   检索用过的command 
tab 补全 
查看命令    如ca+两下tab  则会输出一切ca开头的命令 
上  切换输入过的command 
vim中ctrl+g是查看文件名 
## 常用符号
|     管道符承接作用     左边输出结果作为右边条件   
*     匹配任意数量的任意字符 
?     匹配任意一个字符 
{}     必选 
>     输出重定向,覆盖     
> >      补充,追加 
 <    输入重定向 
<<标准输入,直到输入到分界符才停止   command << 分界符 
如 EOF OT END $PATH * >等 
& 后台执行 
常用 cat         > test.txt          <<EOF 命令三部分大空格划分 
当然也可以 cat >> test << EOF 补充内容 
之后输入内容如下,再输入EOF(你选择的分界符都可以)然后回车输入 
##输入的其他特殊字符:如最下行的,也不会写入 
""    变量解析 
''     原样输出 
``    反引号,优先处理反引号的内容,如echo `cat hong.txt` > nihao.txt 会把hong.txt内容写入进nihao.txt 
$变量在echo   或 $（command）把后面的结果输出给前面作为 
[]括号内任意一个字符如fin [ a b c]*    find [a-e]* 
{}字符匹配   1..100  a-f   千万不要{log1-log100}这是错误的，正确为log{1..100} 
=  等价，重启后就没了 
    空格  如删除多个，解压多个可以空格隔开 rm a b c d 
~ home目录可直接再command中使用  例cp /etc/passwd ~/test 
&&   该symbolic前的命令执行完成，再执行命令后的 
\转义字符,续航符   1转义特殊字符  末尾表换行     再脚本中正则表达如\n \t \$ 
## 高玩（高级玩法）
PATH=$PATH:/test     /test也加入到PATH变 
/usr/bin/pwd     绝对路径运行    
bc    计算器 
！vim   打开上一次的内容  ！ps   ！ping等 
远古之力 
cpio   运维领域的上古底层工具・深耕系统核心的原生力量。它跳过了上层文件操作的冗余封装，直抵文件系统本源，可无损耗保留系统运行必需的全量元信息与特殊文件。裸机恢复、系统铸魂、底层镜像操作等核心场景的专业能力 
奇技淫巧 
sl 
cmatrix 
nyancat
