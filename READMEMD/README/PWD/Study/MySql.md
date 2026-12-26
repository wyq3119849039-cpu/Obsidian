```shell
yum install mysql mysql-server
mysql -uroot -p010113Wyq@
create database wang;
drop database wang;
show databases;
show create database wang \G; #加了\G为纵向表格，不加则是横向
```
基础玩法
```mysql
use wang
create table tb_1(id int); #名字有格式要求
show tables;
desc table tb_1;
show create table tb_1;
show create table tb_1 \G;
drop table tb_1;
#alter
alter table tb_1 ADD name int;
alter table tb_1 drop name;
alter table tb_1 change name age int not null;
#DML Data Control Language
insert into tb_1(id)values(1);
insert into tb_1(id,name)values(3'test');
alter table tb_1 modify name varchar(50); #上面类型是int就该一下Type
delete   from  tb_1 where id=1; #只能删row行
delete   from  tb_1 where   id=2  and sex='man';
update  tb_2 set age=18 where  id=1;
update   tb_1   set name="xiaobai",sex='m'  where  id=2;
select * from tb_1;
select  * from  db1.tb_1 where  id=1 and  sex='m';
select id,name from tb_1;
```