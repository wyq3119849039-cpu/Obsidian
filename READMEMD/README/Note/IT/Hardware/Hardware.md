冯诺伊曼架构 
Memory 

| ROM | read only memory     |     |     |
| --- | -------------------- | --- | --- |
| RAM | random access memory |     |     |
mothetboard/mainboard 
disk 
cpu 
CPU architecture    X86_64   x86  ARM      
64bit/32bit     CPU 的寻址能力、数据处理位宽不同 
cpu缓存，越大越好，一些使用及其频繁的会直接存在cpu caches中 
L1   L2   L3三级缓存     从一级开始，到第三级才去调用memory 
port/interface      i/o devices 
DP VGA HDMI TYPE-C       server : vga 
network interface card      电口  光口 
operation system 

| UI     | gui  tui cli            |
| ------ | ----------------------- |
| shell  |                         |
| kernel | unix/linux /bsd/windows |
存储介质 
机械硬盘 
磁头,盘片，扇道，扇区sector,磁道 
sector 存储介质的最小寻址单位/读写单位 
###磁道是一个完整的⭕圆圈，不是被扇区分割的 
系统层面的inode对应block，block对于物理层面sector 
inode和block都是软件层面的，不具备物理意义 
##机械硬盘为physcial sector，nvme,m2,pcie等为logical sector 
转速： 5400-7200     10000-13000 
sata接口，机械硬盘的线连     
Msata     
固态硬盘 
NVME 
PCLE 
M.2 
HDD   SSD 
当在Linux上输入fdisk -l后会输出 
##第二自然段介绍 

| device                                                     | boot          | start | end | sectors | size | id  | type |
| ---------------------------------------------------------- | ------------- | ----- | --- | ------- | ---- | --- | ---- |
| sd[a-z] <br><br>vd[a-z] <br><br>nvme0n1 <br><br>hd[a-z]已淘汰 | 带*号表示boot在此分区 |       |     |         |      |     |      |
磁带 数据备份时的高性价比选择，一般不用 
软盘  
hard load blance        硬负载均衡器 
传输介质 
铜线电缆,光纤电缆,同轴电缆,无线介质 
电容 
平行电容 
两边铁片,中间绝缘层 
铝电解电容的典型内部结构（卷绕式，最常见的大容量电解电容） 
另一种卷绕式 
陶瓷片式多层电容（MLCC）内部结构（现代手机、电路板上最常见的贴片电 
容）
