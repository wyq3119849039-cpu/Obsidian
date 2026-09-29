# DevOps/Git Ops     Development  Operations云开一体化
目的：加速交付   提高质量  增加配合 
关键词 

| CI  | Continuous Integration         | 持续集成    |
| --- | ------------------------------ | ------- |
| CD  | Continuous Delivery/Deployment | 持续发布/部署 |
# Automation
install opreting system 
kickstart是实现批量自动化部署操作系统的核心方式 
cobbler 开源的linux系统批量部署工具，适合大型集群自动化 
auto ops 
puppet    早期工具，linux/Windows。集中管理和配置，可批量控制，模块丰富 
salt stack   open source 自动化工具，专注一配置挂你，远程执行和事件驱动的自动化 
核心优势  实时   高并发  灵活性 
核心架构  master-minion mode:  master节点   minion节点    
无agent模式  （salt ssh）   
通讯协议  基于zeroMQ 或RAET   基于python开发 
PSSH        parallel SSH 
是ansible的轻量化下位替代，在生产环境中，如果设备数量极少，且无聊。了可以考虑用一下 
优点    轻量级  高并发   理论延迟低    脚本灵活 
核心组件    pssh   pscp   prsync   pnuke    pslurp 
install pssh 
ansible 
基于python开发，有社区版和商用版本，由Paramiko $ PyYAML两个重要模块组成 
cent8安装 
wget  https://cdn-ubi.redhat.com/content/public/ubi/dist/ubi8/8/x86_64/appstream/os/Packages/s/sshpass-1.09-4.el8.x86_64.rpm 
dnf  -y install  sshpass-1.09-4.el8.x86_64.rpm  
wget [ftp://ftp.icm.edu.pl/vol/rzm5/linux-centos-vault/8.4.2105/configmanagement/aarch64/ansible-29/Packages/a/ansible-2.9.27-1.el8.noarch.rpm](ftp://ftp.icm.edu.pl/vol/rzm5/linux-centos-vault/8.4.2105/configmanagement/aarch64/ansible-29/Packages/a/ansible-2.9.27-1.el8.noarch.rpm) 
dnf  install  ansible-2.9.27-1.el8.noarch.rpm 
ansible --version 
# Docker
前置概念 
云计算服务模式： IaaS  PasS   SaaS      
云计算部署模式： 公有云  私有云   混合云 政府云 
虚拟化 
网络虚拟化vxlan   virtual eXtensible LAN虚拟扩展局域网 
服务器虚拟化 cpu mem disk 
- 基于服务器虚拟化  `vmware  esxi   PVE(Proxmox VE)   Openstack`  
- 基于OS虚拟化:  windows  -->  vmware wrokstion   virtbox    KVM 
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │应用程序A    │ │应用程序B    │ │应用程序N    │ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘                 │                                 │                                 │ ┌──────▼──────┐ ┌──────▼──────┐ ┌──────▼──────┐ │客户机OS1    │ │客户机OS2    │ │客户机OSN    │ │独立完整内核 │ │独立完整内核 │ │独立完整内核 │ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘        └───────┬───────┴───────┬───────┘                │               │         ┌──────▼──────┐         │ Hypervisor │         │ 虚拟化层   │         └──────┬──────┘         ┌──────▼──────┐         │ 宿主机OS   │         └──────┬──────┘ ┌──────────────▼─────────────────────────────┐ │           物理硬件(CPU/内存/磁盘)          │ └─────────────────────────────────────────────┘ 
┌─────────────┐ ┌─────────────┐ ┌─────────────┐ │容器1(应用+依赖)││容器2(应用+依赖)││容器N(应用+依赖)│ └──────┬──────┘ └──────┬──────┘ └──────┬──────┘        └───────┬───────┴───────┬───────┘                │               │         ┌──────▼──────┐         │Docker引擎  │         └──────┬──────┘         ┌──────▼──────┐         │ 宿主OS(共用内核) │         └──────┬──────┘ ┌──────────────▼─────────────────────────────┐ │           物理硬件(CPU/内存/磁盘)          │ └─────────────────────────────────────────────┘ 
docker三大件   images   container    registry 
### part 1
install docker           docker office web--docs--manuals--dockerengine 
sudo dnf -y install dnf-plugins-core 
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo 
##以上为一行 
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin 
##以上也是一行 
sudo systemctl enable --now docker 
sudo docker run hello-world 
##国内代理配置     json文件 
cat > /etc/docker/daemon.json <<EOF 
 { 
"registry-mirrors": [ 
"[https://docker.m.daocloud.io](https://docker.m.daocloud.io)", 
"[https://docker.imgdb.de](https://docker.imgdb.de)", 
"[https://docker-0.unsee.tech](https://docker-0.unsee.tech)", 
"[https://docker.hlmirror.com](https://docker.hlmirror.com)", 
"[https://docker.1ms.run](https://docker.1ms.run)", 
"[https://func.ink](https://func.ink)", 
"[https://lispy.org](https://lispy.org)", 
"[https://docker.xiaogenban1993.com](https://docker.xiaogenban1993.com)" 
 ] 
} 
EOF 
systemctl daemon-reload 
systemctl restart docker 
docker command 
docker -h                          help 
docker run --help 
docker run image-name 
docker run -d -P   
docker pull    image-name               nginx   redis 
docker images                   docker image list 
连招 
### -d daemon    -P随机映射端口    不能使用  -  只能使用 '_'下划线
docker run --name nginx_proxy --hostname host_proxy  -d -P --restart always nginx:latest 
docker ps -a       ##不带a只查看当前运行的，带了-a查看所有状态stop/created 
ss -luntp 
curl ip:port 
输出内容 
[root@localhost ~]# curl 192.168.72.161:32768 
<!DOCTYPE html>
 <html>
<head>
****************************************** 
docker run -it centos:centos7.9.2009 /bin/bash    运行一个基于系统的container 
# -i --interactive              -t --tty
docker exec -it {container-ID}  /bin/bash           
#进入docker后，会发现是一个极其精简版本的Linux，process在此上运行 
### part 2
save laod image 
docker save -o test.tar nginx:latest          
#-o output  保存到为image而非container ID 
docker laod -i ./test.tar  
docker rmi {image-ID} 
docker rm {container_ID}          docker  stop/start   {container_ID} 
create container 
docker create   | docker container create         --name   --hostname 
docker create --name nginx02 --hostname host02 nginx:latest  ##--name一定要写在nginx:latest前面 
run docker 
docker run {option} image {command} {ARG}    arg给容器中程序的参数 
-p映射端口  -P/--pulbic-all随机端口  -d/--deatch后台运行  --rm测试后就推出 
连招  docker run --rm -p81:80 nginx:latest echo "hello world" 
#81宿主机端口    80容器内部端口 
docker inspect {conntainer_ID}   
拓展技能docker inspect --format '{{.NetworkSettings.IPAddress}}'查看文件名 
dockers logs -f {container_ID} 
docker commit {containe_ID/name}   test01    #将运行中的container提交为image 
##制作自己的container需要，先运行一个，然后commit，再save 
创建一个镜像 
docker pause {container_ID/name} 
docker commit {container_ID/name}  test01 
docker images | grep test01 
docker save -o test.tar {container_ID} 
scp  test.tar  root@192*****: 
##接下载在被传输的节点上运行test.tar 
docker load -i ./test.tar 
docker image 
docker run --name test -d -P {image_ID/name} 
docker ps 
docker start/stop/restart/pause    {container-ID/name} 
docker run --name test -d -P --restart always nginx:latest   #可设置重启测率 
### Part 3
vlume 
docker volume create test 
docker volume rm test 
docker volume ls 
# kubernetes
容器编排技术 
管理docker 
docker compose单机编排技术       docker Swarm多节点编排技术 
google创建了k8s，在2014年开源。以管理容器。源于Google15年盛传环境的运维经验，同时汇聚了社区最佳的创意与实践。google的brog可以说是k8s的老祖，用go Language开发 
##容器有多种，主流商业使用的为podman和contained，以及专为k8s设计的轻量级CRI-O。 
#编排平台： kubenetes,  docker Swarm, Nomad 
#RedHat使用的容器技术为Podman，编排系统为OpenShift（定制版k8s） 
what is kubernetes/k8s 
名字由来k8s   8个字母/安装8次才能成功 
what can kubernetes do? 
| 自动化上线&rollback  | 项目上线时，按步骤更改，同时u监视程序状态以确保不会终止所有实例，如出现问题，kubernetes会rollback                    |
| --------------- | ----------------------------------------------------------------------------- |
| 服务发现&loadblance | 给每个pod提供一个ip与dns，并实现负载均衡                                                      |
| 存储编排            | 自动挂载所选择的存储系统，包括本地存储，公有云提供商存储或iSCSI/NFS这类的网络存储系统                               |
| Secret&配置       | 定义配置文件；假设容器r已挂在volume <br><br>部署更新Secret和应用程序，而不必重新构建镜像容器，且不必将软件栈配置中的秘密信息暴露出来 |
| 自动装箱            | 可限制容器消耗的资源上限                                                                  |
| 批量执行            | 批量处理ci工作负载，在期望时替换失效的容器                                                        |
| 自我修复            | 崩溃后会重启容器，必要时替换整个pod。发生大范围故障时，重新挂载存储，自动缩扩容，实现节点级别自我修复能力                        |
| 水平缩扩容           | 命令，配置文件，ui界面，使cpu，mem自动缩扩容                                                    |
| protocal stack  | 为pod&service分配ipv4 ipv6                                                       |
| 扩展性设计           | 无需更改上游源码即可扩展kubernetes cluster                                                |
what can't k8s do? 
kubernetes并非传统的paas，实在容器级别运行，并非子啊硬件级别，提供了一些普遍适用的功能。如部署，扩展，loadbalance，允许user集成日志记录，监控和告警方案。但是并非monolithic（单体式）系统。且支持热插拔，可选择。！！！既非hardware也非system，而是container级别 
*不提供也不要求配置用的语言，系统（如jsonnet），提供了声明性api。该声明性的API可以由任意声明性的规范构成 
*不止是一个编排系统，也消除了编排的需要。编排技术定义是执行已定义的工作流程：如先a后b再c。二kubernetes包含了一组独立可组合的控制过程，持续的提供当前状态运行至期望状态，而不需要集中的控制。 
下图：三种部署模式系统，虚机，容器 
kubernetes架构 
kubernetes cluster 由一个contoller plane 和一组运行container化的应用的机器组成:工作机器称为work node。每个cluster至少需要一个word node来运行pod 
Master Node/Control Plane 
| api-server         | 统一入口；不仅是api，也是control plane的前端。以RESTful风格进去到集群中                                        |
| ------------------ | -------------------------------------------------------------------------------------- |
| scheduler          | 定义与监听，未指定运行节点的pod；并选择节点来让pod在上运行                                                       |
| controller-manager | 从逻辑上讲，每个controller都是一个单独的就process，是为了降低复杂性。它们都被编排到了一个可执行文件，并在同一进程中运行。一个资源对应一个contoller |
| etcd               | 一致且高可用的键值存储，分布式的配置存储;状态，pod，操作等数据。                                                     |
##API Service RESTful是一套基于 HTTP/HTTPS、通过 URL 定位资源、用 HTTP 动词操作资源、并支持 Watch 长连接的声明式接口体系。kubectl 本质上就是封装了这些 REST 调用的命令行工具。再交给etcd进行存储。 
##独立控制，弱隔离，一个pannic全崩溃，资源竞争高。controller是控制pod的期望值，而非控制pod本身。pod是container的运行环境，而非控制container。 
组件启动顺序 
1按照客户-后端的信息流通顺序：API-service     scheduler  etcd    controller 
2从程序启动角度：etcd   api-service scheduler controller 
问：etcd起不来常见的可能性    磁盘爆满   目录权限   集群配置不一致   文件损坏   内存不足OOM 
端口被占用或防火墙拦截（常见于etcd与master分开的系统） 
Work Node 
| kubelet                  | 在每个node上运行，保证containners运行在pod中，管理container。类似于一个小主管，接受要求，安排规划，监督。如.解读yaml，然后交给runtime执行                                                                 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| kube-proxy               | 维护网络规则，如果system提供了数据包过滤层，则kube-proxy会用它实现网络规则，否则只做留流量转发；支持负载均衡等                                                                                          |
| container-runtime/docker | 真正的启动引擎。容器运行时管理container的执行&TTL（time to live），隔离环境，k8s支持许多容器运行环境。containnerd,CRI-O,kubernetes-CRI{containner interface}。拉取镜像，启停container，资源管控，管理镜像层与本地存储 |
Addons扩展组件 
网络插件     k8s本身不实现网络通讯具体的方案，只是规定了一个要求：集群内每个pod都有一个独立的ip，并且内部任意两个pod可以不经过nat直接通讯。 
DNS   --> 域名解析系统     由于重启会跳ip，因此只要写死domainname 
重要概念 
| Pod              | The smallest deployment unit.                             | Pod中的Container是共享网络的，生命周期短暂，一个Pod可包含多个Container |
| ---------------- | --------------------------------------------------------- | ----------------------------------------------- |
| Contoller        | 确保pod副本数量，有/无状态pod                                        | 可确保多有node运行同一个pod，一次性/定时任务                      |
| Service          | 定义pod访问规则                                                 |                                                 |
| Configmap&Secret | Objects to store configmap data and sensitive information |                                                 |
| namespace        |                                                           |                                                 |
##有/无状态：有/无规定，如存储，网络ip固定等 
Install 
单master集群/多master集群（master负载均衡） 
配置要求： 
test      master  2core   mem>4G              node    4core   mem>8G 
product   
master    三master以上奇数   4core    16G    200G;SSD 
node     8core 16GB   300GB;SSD 
kubeamd 
首推 
binary installation 
安装8此
