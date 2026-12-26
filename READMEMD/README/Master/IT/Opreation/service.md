忠告  
不要远程关闭服务器         不然无法再次启动，除非那边有人 
重启前，终止任务            高速存储时断电或重启，容易损坏 
shutdown-r now           这条命令是关闭任务关机，安全 
sync                               可以重启前执行几次 
不要执行高负载命令在访问高峰期        高负载可以在凌晨四五点执行 
远程配置防火墙，不要把自己踢出服务器       可以在本地配置好，复制 
指定合理的密码并定期更新           
合理分配权限     给予用户最低权限原则   能用普通用户就绝不用root 
定期备份重要数据和日志 
常见service（middleware） 
what is middle ware： 介于system与application之间的通用软件，其目的是为了解决硬件，系统的差异，提供标准化的通用服务 
ssh 
web           nginx     
database 
缓存服务 
消息队列 
open ssh service  

| ssh  | secure shell                 |
| ---- | ---------------------------- |
| ftp  | file teansfer protocol       |
| sftp | scure file transfer protocol |
| scp  | scure copy                   |
ssh-add     ssh-keysign    ssh-keyscan     ssh-keygen 
sshd   sftp-server    ssh-agent 
yum   opensshd   opensshd-server  opensshd-clients 
tree /etc/ssh 
做免密 
ssh-keygen   #生成公钥私钥~/.ssh/known-host 
#第一次连接会生成root/.ssh/known_host 
ssh-copy-id username@ip 
ssh-copy-id  ip    ##直接ip 
ssh-copy-id wang@192.168.18.188     #不加user默认为当前user 
#client把公钥给对方。客户端想匹配，则提供之前给的公钥，若与私钥匹配的上，则免密连接
