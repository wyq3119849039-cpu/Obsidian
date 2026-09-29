开发语言介绍 
机器语言  01010101 
高级语言   C C# C++ JAVA .net   Python   Golang(GO) 
低级语言  汇编语言 
编程语言分类 

| 面向对象 | java   | python | C   |      |       |
| ---- | ------ | ------ | --- | ---- | ----- |
| 面向过程 | python | Golang | PHP | Perl | Shell |
python --->Dev ops     机器学习  ai 
go   云原生 
What is shell  
shell 是和application并列的，几乎可以说就是一个application。但是可以调用的功能强大。是uer和kernel之间的bridge 
命令行解释器(ls -l等)     scripts language    
MoreVersion   bash      sh    Zsh 
Shell scripts 
示例 
启动test.sh 
sh test.sh 
bash test 
chmod +x  test.sh      ./test.sh 
cat > test.sh << EOF 
> #! /bin/bash        ##使用bash 
> hostnamectl 
EOF 
chomod +x test.sh 
sh test.sh    
sh -x test.sh      ###-x测试 
###文件后缀不带sh也可以，此举为了人类分辨 
#############此为注释块################## 
echo -e     ##-e 为执行转义字符\\\ 
小连招：  echo -e \\man   >>  test 
printf输出语句：与c中的printf是不同的实现。shell是弱类语言，data type没那么严格，frintf接受的本质皆为字符串，类型是格式说明符号，格式说明（用来定义如何格式化输出字符串/数字） 
cat >test << EOF 
#!/bin/bash 
sleep 5 
printf "hello world \n\a" 
#睡眠5s后开始 
#\n换行    \a蜂鸣器Alarm提示音 
[root@localhost ~]# sh t 
hello world[root@localhost ~]#  
#不换行的下场 
printf "age: %d \n" 18 
printf "name %s\n"  "wang" 
#%变量    n-->num    s--/string 
#str -->string 
read  
read -t 5 -s -p  "what's your name"     
# -t 5 timeout 为5s之内   -p prompt   -s不显示输入内容,用于passwd
[root@localhost ~]# cat t.sh  
#! /bin/bash 
##########welcome###### 
read -p "name?" name 
read -s -p "password?" password 
echo 
echo "welcome to here ${name}" 
printf "welcome'%s'\n"  ${name} 
[root@localhost ~]# sh t.sh  
name?wang 
password? 
welcome to here wang 
welcome'wang' 
制表符\t        print  hello\tworld     会有四个空格 
\a 想铃 
换行  \n 
\v     垂直换行 
占位符 
%d数字   peintd "age:%d \n"                 25 
%s string     printf "your name:%s \n"        "wang" 
[root@archlinux ~]# cat t 
#! /bin/bash 
printf "age:%d \n" 25 
printf "name:%s \n" wang 
################read############# 
read -p "what was your mission in shanghai?" mission 
read -s -p "what is yout password?" passwd 
echo 
printf "welcome to shanghai \n" 
printf "mission ${mission}\n" 
printf "passwd ${passwd}\n" 
[root@archlinux ~]# sh t 
age:25 
name:wang 
what was your mission in shanghai?1234 
what is yout password? 
welcome to shanghai 
mission 1234 
passwd 4321 
variable变量 
定义变量 
=赋值运算 
VariableName=“value”      ##定义不需要$$ 等号前后没有space 
规则   1首字符必须为字母（a-z，A-Z）  
          2中间不能有空格，可以使用下划线 
          3不能使用标点符号 
          4不能使用bash里的关键字，可用help查看   如ls，top等 
          5不能使用特殊字符及数字作为首字母 
          6驼峰形式WhoAreYou 
a=1     a1=2      age=25 
echo -e "\033[5;33m闪烁文字\033[0m" 
变量 
1局部变量   --->某个用户         
在脚本或命令中，仅在当前shell实例有效，其他shell不能访问 
临时变量 
如alias      alias  ll=ls -l        alias rc=redis-cli 
然后~目录/或当alias运行的目录下就有.bashrc 
vim .bashrc       
添加 alias rc=‘redis-cli’ 
cource .bashrc 
2环境变量 
/etc/profile 
[root@localhost ~]# cat t.sh  
#!/bin/bash 
user="wang" 
age=25 
sex="man" 
echo ${user} 
echo ${age} 
echo ${sex} 
echo $PATH 
[root@localhost ~]# sh t.sh  
wang 
25 
man 
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/root/bin 
3特殊shell变量 
| $0    | scripts'name                                                               |
| ----- | -------------------------------------------------------------------------- |
| $n    | 传递给脚本或函数的参数，n为数字，表第n个参数                                                    |
| $#    | 传递给脚本或函数的参数个数                                                              |
| $@    | 传递给脚本或参数的所有参数                                                              |
| $?    | 非0为失败                                                                      |
| $$    | 当前process 的pid                                                             |
| $PATH | shell内部启动目录，也就是linux基础命令的目录环境 <br><br>##把命令放到这些目录下，就成为了内部命令。当然最好放在~/bin目录下 |
[root@localhost ~]# cat test.sh  
#! /bin/bash 
echo "scripts name" $0 
echo "first option" $1 
echo "second option" $2 
echo "third option" $3 
echo "option nuber" $# 
echo "list all option" $@ 
echo "list all option" $* 
echo $? 
echo $$ 
echo -e "\va\vb\vc" 
[root@localhost ~]# sh test.sh 1 2 3 
##要输入参数，如1 2 3 
scripts name test.sh 
first option 1 
second option 2 
third option 3 
option数量 3 
list all option 1 2 3 
list all option 1 2 3 
0 
1646 
a 
 b 
  c 
#echo -e 的e为开启转义符解析 
命令替换 
先把执行结果保存，在适当的地方输出 
`command`    注意这是键位~` 反引号   不是单引号，在esc键下方 
[root@mysql-slave01 part1]# vim   test 
# 获取进程ID
port=`ss  -luntp  | grep  :22 | awk  '{print $5}'| awk -F: '{print  $2}'` 
echo ${port}   ##awk ''单引号      =''   单引号 
sh test 
###用port=   是因为我们在查找端口，好分辨 
if使用 
if [ $1 == aaa ];then         ##注意空格 
      echo    "重启" 
fi 
echo "$?" 
Shell  脚本学习-运算符 
| +   | add       | expr $a + $b          | expr 5 + 5      |
| --- | --------- | --------------------- | --------------- |
| -   | reduce    | expr $a - $b          | expr 7 - 4      |
| *   | 乘         | expr $a \* $b         | expr 3 \* 8     |
| /   | 除         | expr $b / $a          | expr 4 / 2      |
| %   | 取余        | expr $b % $a          | expr 20 % 3     |
| =   | 赋值        | a=$b      b值给a        |                 |
| ==  | euqal     | [ $a == $b ]   一共四个空格 | 比较数字，true/false |
| !=  | not equal | [ $a != $b ]   返回true | 比较数字true/false  |
''特殊含义    “”纯文本
