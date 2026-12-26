**Windows重置网络**
#登录不上去，如SDP等，可重置网络尝试
```shell
netsh winsock reset catalog
netsh int ip reset
netsh int ipv4 reset
netsh int ipv6 reset
netsh winhttp reset proxy
ipconfig /release
ipconfig /renew
ipconfig /flushdns
```
**最新链接**
四共sdp下载链接: https://yun.139.com/shareweb/#/w/i/2vMByhCc3vR0m  提取码:4kdw  复制内容打开中国移动云盘手机APP，操作更方便哦
备用地址https://yun.139.com/shareweb/#/w/i/2ygb6vgJMP9al提取码:m0iu
**可拨打集中化4A客服电话**，0731-82447300转2再转1，进行问题咨询。
**手机FIDO**
https://fidodl.it.10086.cn:19004/download/download.html
**如何开通账号**
【腾讯文档】中国移动四共科技创新平台账号开通&登录指引
https://docs.qq.com/doc/DY1dkQUhjT1VOc3Va
**重置密码**
编辑短信CXZH发送至106589665873,查询主账号及SDP权限信息；
收到短信后的排查方法 解决方法：
  1.密码过期：今天日期大于密码有效期，发送短信CZMM至10658966587388进行4A账号密码重置;
  2.sdp账号过期：今天日期大于sdp账号过期有效期，请到账号统一管理平台上提变sdp延期工单;
  3.主账号账号过期：今天日期大于主账号有效期，请到账号统一管理平台上提变sdp延期工单;
**ca证书安装**
方式一：1）Windows支持一键安装，从下述网盘下载工具，右键管理员打开，选择证书一键执行；2）Mac支持一键安装，从下述网盘下载工具，根据提示操作即可，运行会提示，未知开发者，点允许即可，证书建议放在~/certs/这种目录下；3）国产系统支持一件安装，从下述网盘下载工具，支持三种uos-arm、uos-amd、麒麟操作系统，根据提示操作即可。4）链接: https://yun.139.com/shareweb/#/w/i/2w2KGL85cXzsh  提取码:ic11
方式二：手动安装，参照指引 https://www.kdocs.cn/l/cipQIhxyBRaQ
**校验ca证书安装位置**
```php
可在 CMD 窗口执行inetcpl.cpl打开 Internet 属性面板，核验证书存放存储位置、发布者信息是否匹配规范要求：
server证书：存放至【中间证书颁发机构】证书存储区
root证书：存放至【受信任的根证书颁发机构】证书存储区
```
内容---证书     c开头尾号2048
收信人办法机构----root尾号2048
其他     浏览器设置----搜索证书------证书管理-----
搜2048
再去你的证书---导入证书---
**SDP显示null**
SDP有效期至(null)问题新解决方案：用户短信查询 SDP 返回有效期至 (null)，但同步本地系统时钟为最新时间后，可正常完成登录。
当前验证情况：已积累 1 例成功样本，后续需继续收集更多案例复现验证，确认方案普适性。
推测原因：SDP 有效期解析受设备本地时间异常影响，时间校准后可绕过该 null 异常完成鉴权登录。
**应用程序无法正常启动(0xc000007b)。请单击”确定”关闭应用程序**
原因为SDPwatchdog没有打开，需要手动在目录打开
**端口探测失败**
同步系统时间
**SDP登录成功但web认知失败**
重新登录SDP
**北信源**
北信源Windows系统安装包   
链接: https://yun.139.com/shareweb/#/w/i/2xop3Kh9mFfkq  
提取码:cfsi
##### 报错
短信显示sdp有效期null 之前方案 同步系统时钟可行可解决登陆异常问题，现在不行，需要账管平台提单延期
**web无法访问**
杀毒扫描--信任区SDP\ztgClient\SdpChan\release\sdpchan.exe还有启动的.exe文件，hosts对应的域名是portal.it4aa.cmit.cmcc
```shell
10.102.247.6  wiki.4c.hq.cmcc
10.102.247.12  transfer.rdcloud.4c.hq.cmcc
10.102.247.12  s3.rdcloud.4c.hq.cmcc
```
说不定还有亚信安全SDP，需要把其他的相同域名注释掉正确应该是10.102.247.14
其他还有172.21.163.56 code.rdcloud.4c.hq.cmcc
# 灵畿平台问题
创建账号权限问题
```php
权限大小说明：拥有者 > 管理 > 配置 > 协作 > 访客
角色权限说明
【管理】拥有代码仓库全部权限;
【配置】拥有代码仓库的全部权限，不包括删除代码仓库、清空代码仓库以及转移代码仓库;
【协作】能推送代码，新建和删除分支，新建和删除标签，创建合并请求;
【私有代码仓库访客】在私有代码仓库内不能操作代码相关编辑动作，但可以下载代码，可以Fork代码仓库、在Fork代码仓库下发起向主代码仓库的合并请求;
【公开仓库访客】在公开仓库可以Fork仓库、在Fork仓库下发起向主代码库的合并请求、下载代码。
```
【腾讯文档】中国移动四共科技创新平台账号开通&登录指引
  https://docs.qq.com/doc/DY1dkQUhjT1VOc3Va
# AI coding
**报错损坏**
```shell
```
操作手册2.1macos安装：https://jzzntptsf1z.feishu.cn/wiki/QzJjwszJri0CvjkgCVicSjWVnEb
# 制品
文件上传情况
```php
灵畿平台上传制品情况：
（1）Maven：
①单文件是最大 100M；
②多文件上传单个文件不超过 2G，数量不超过 50 个
（2）其他类型：
①单文件上传支持大文件上传，上限不超过 100G
②多文件上传单个文件不超过 2G，数量不超过 50 个
```
制品一直处于分发中
可能是选择测试环境，测试环境的仓库不全面，改为生产环境，这个比较全，可以拉取的比较多
# 网络策略
```shell
【持续部署-磐基接入】
1、版本要求：24.01.01.sp08以后
2、查看接入文档的2.1网络开通集群部分：https://www.kdocs.cn/l/clIkEKDsHNio
3、openapi权限要求见上文链接的2.4磐基部署“流程需要授权的接口” 、收集openapi地址和网络策略一并发送
邮件
邮件发送liucm9@yeah.net  抄送  wangyongping@chinamobile.com
简述事由并标注agent名称和研发空间名称(agent名称通俗易懂即可，支持大小写字母数字下划线)
```
```shell
制品分发需要先开通网络策略
参考文档https://www.kdocs.cn/l/ctiPjvs7cdzm流程，根据目标仓库所在资源池及域就近选择灵畿代理节点
参考文档https://www.kdocs.cn/l/clIkEKDsHNio内容网络开通模块
。填写网络策略表并发送至 devops_it@chinamobile.com
抄送 lutianxing@chinamobile.com；待双侧网络策略开通后
在节点配置页面选择已生效的代理节点进行连通性测试即可
```
【持续部署网络策略开通】
一、主机/Docker接入
1. 网络开通：参考接入文档2.1网络开通部分：https://www.kdocs.cn/l/clIkEKDsHNio
2. 请联系租户管理员下发agent；下发完成后，收集agent名称及启动链接。
注：需告知租户管理员agent名称和研发空间名称(agent名称通俗易懂即可，支持中文大小写字母数字下划线)

二、K8s接入

1. K8s 集群版本要求：1.23‑1.30
2. 网络开通：收集 apiserver 的 IP 与端口，参考接入文档2.1网络开通部分：https://www.kdocs.cn/l/clIkEKDsHNio
3. Token 生成请查阅上述文档 2.3k8s部署章节，将token及网络策略一并整理发送邮件。

三、磐基接入

1. 磐基版本要求：24.01.01.sp08及以上
2. 网络开通：收集磐基集群控制面IP与端口，参考接入文档2.1网络开通部分：https://www.kdocs.cn/l/clIkEKDsHNio
3. OpenAPI权限要求详见文档2.4磐基部署中 “流程需要授权的接口”，收集OpenAPI地址，同网络策略一并发送邮件。

四、第三方插件部署

1. 网络开通：收集第三方插件服务IP与端口，参考接入文档2.1网络开通部分：https://www.kdocs.cn/l/clIkEKDsHNio
2. 租户侧工具开发及部署功能调试，参考《持续部署对接第三方平台使用手册》：https://wiki.4c.hq.cmcc/cmdevops-wiki-web/wiki/CMCC/space/四共科技创新平台操作手册 /doc/529627
##### 账号权限
https://docs.qq.com/sheet/DWWJhY2xWZHFxcVhj?tab=BB08J2
具体详情 申请平台级角色 步骤如下：
申请人需向自己租户下的租户管理员发送正式邮件申请，并抄送直属上级领导。注意以下内容：
1）邮件标题：平台角色申请-[申请人姓名]-[申请角色]  
2）邮件正文必须包含：
①所属部门/项目：xxx
②申请的平台级角色：...等
③详细申请理由：必须详细阐述所参与的项目、具体任务，以及为何需要此权限
④预计权限使用时长：长期或项目具体结束日期
3）申请项角色时，申请人需提供该项目的项目经理知情并同意的证明截图。
#### 连通性测试
1制品分发与部署不能用同一个链接，这是两套模式
2租户自带环境接入灵畿平台流程https://www.kdocs.cn/l/ctiPjvs7cdzm按其流程选择就近代理节点
# 项管
**1 找不到项目**
可以让项目的项目经理把你加到项目成员中
或者你在空间下把项目的项目成员（自有人员）添加到空间成员中并分配空间管理员角色，那这位同事也能来空间下关联项目了
现在不涉及代码开发的，都不同步  需要找单位接口人在管理域修改字段为是。空的也是不会同步 需要单位接口人修改下，自动会同步，大概2h左右
2一定要代码仓库关联项目
3请各位老师让用户（项目经理），在管理域我的项目管理-我的项目中查看一下项目中这个字段是什么，如果项目是资本化的项目，是否涉及代码开发字段为否或者空，则由单位接口人去进行编辑修改，如果是费用化项目，则需要发起变更流程进行修改。
# cicd
1需要把制品源码上传到平台再编译一遍
2自己的制品的路径需要多创建几层，且是到文件名的
**制品分发网络策略开通参考流程**
https://www.kdocs.cn/l/ctiPjvs7cdzm
# 持续构建
**1 构建失败**
```shell
[Maven构建] [2026-10-20 16:57:42] [ERROR] Error executing Maven.
[Maven构建] [2026-10-20 16:57:42] [ERROR] The specified user settings file does not exist: /home/devops/agent/workspace/1fabe667a8e04b5a8dfc2582086e0a11/./settings.xml
```
1#解压tar的时候，目录为./test/test/工程文件，配置设置的时候制作了一层./test
2路径错误，您也许需要增加命令 cd 目录
3文件名问题   有的不是settings.xml而是settingxml。不带s
# CD
持续部署Agent添加路径：全部菜单→配置中心→持续交付配置→持续部署配置→主机 Agent 管理→新建 Agent，需平台级配置工程师权限。
# Git
当报错
```shell
Administrator@DESKTOP-JC4QN9T MINGW64 ~/Desktop/New folder (2) (master)
$ git push origin master
To http://code-xxjs.rdcloud.4c.hq.cmcc/osc/XXJS/dw_wangyunqi2-hq.cmcc/WyqDbeaver.git
 ! [rejected]        master -> master (fetch first)
error: failed to push some refs to 'http://code-xxjs.rdcloud.4c.hq.cmcc/osc/XXJS/dw_wangyunqi2-hq.cm
cc/WyqDbeaver.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
输入这个git pull origin master --allow-unrelated-histories
#原因是历史合并冲突
### 测试需求
**需求开发完备度不达标**
重新打开--进入详情页--下来，查看进度需求覆盖率。再去看测试用例是否关联全然后去编辑用例---选择需求这里要勾选上。去测试计划，先更新再执行
# 制品
https://www.kdocs.cn/l/ctiPjvs7cdzm 制品分发参考 流程1：租户自带制品库接入（制品分发）
制品库操作手册v2-1226：https://www.kdocs.cn/l/capDO20ZSigy
# 代码仓库
**代码开发不达标**
关联的项目是否正确
**仓库不存**
是刚迁移过来的仓库吗？
**评审人**
不能是团队成员，必须是成员
**分支命名不符合规范**
```py
不能与现有分支重名，分支名称仅能包含中文、字母、数字、 '-', '_', '/', '.'，只能以中文、字母、数字为开头和结尾，不能以 'refs/'开头，不能以'.lock'结尾，不能包含'//', '/.'，总长度1-128，全中文输入<=42/
```
```shell
#批量上传参考内容
https://docs.qq.com/doc/DVm5DWVBYcllxRm1l?nlc=1 参考这个maven批量上传脚本
• 用git客户端可以执行这个脚本，windows可以下载这个软件。进入git bash里面就是shell操作终端，能运行基本的命令
• 使用该脚本，修改上传账密，以及仓库地址后，将该脚本放置依赖目录的最外层，运行即可
• 您在windows先安装git，然后使用git bash
• 将这个脚本放在你的包文件夹下，然后cd 到这个文件夹（注意windows的路径包含的反斜线在git bash上无法识别，建议手动进入）
• sh maven_upload.sh -u 令牌KEY -p 令牌Token -r http://artifact.nc.rdcloud.4c.hq.cmcc:80/artifactory/仓库名称/文件夹名称/
```
```shell
#报错内容yejianpeng@yejianpeng-1 MINGw64 /e/idea2025Pro/ngfvD/ngfv.git
git push lingji23 --mirror
(BARE:master)
Enumerating objects: 413984, done.
Counting objects: 100% (413984/413984),
done.
Delta compression using up to 4 threads
Compressing objects: 100% (138210/138210),
done.
Writing objects: 100% (413984/413984), 73.78 MiB | 69.18 MiB/s,
done.
Total 413984 (delta 161359), reused 413984 (delta 161359)
fatal: the remote end hung up unexpectedly
fatal: the remote end hung up unexpectedly
Everything up-to-date
3设置
git config --global http.postBuffer 524288000
git config --global http.version HTTP/1.1
git config --global core.compression 0
git config --global http.lowSpeedLimit 0
git config --global http.lowSpeedTime 999999
```
文件过多，比如上一个有41万个文件
就分开推送，先推分支再推tag
### ai
AI生成代码并新增编辑文件算有效调用 考核统计有效调用
# 项管
**01两个项目在不同域** 为什么我看不到我的项目？
您可能在开发域找管理域的项目，或者在管理域找开发域的项目i
# 需求管理
1上游同步的无法在下游进行修改，如一级二级需求平台流转的，则您需要回到上游平台进行修改
# 考核
```shell
入驻：研发空间关联项目
需求：初始需求关联项目
代码：代码仓关联项目
制品：制品库关联项目
构建：ci任务关联项目并在关联后执行成功
部署：cd任务/制品分发任务关联项目并在关联后执行成功
测试：用例库关联项目（基线库无法进行关联需要新建）
```