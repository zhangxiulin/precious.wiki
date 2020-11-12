# mysqldump 只导出表数据，而不导出表结构

`mysqldump -u root -proot -t sbtest3   in_shorturl_info -w "true limit 10, 200000" > /home/sdbadmin/mysqldump1112/in_shorturl_info_bak_20w.sql` <br/>
`mysqldump -u root -proot -t sbtest3   in_shorturl_info -w "true limit 10, 14000000" > /home/sdbadmin/mysqldump1112/in_shorturl_info_bak_1400w.sql` <br/>

参数说明：<br/>
-w参数：等价于--where，后面跟“限制条件”；<br/>
-d参数：等价于--no-data，含义是不导出任何数据，只导出数据库表结构；<br/>
-t参数：等价于--no-create-info，含义是只导出数据，而不添加CREATE TABLE语句；<br/>
--set-gtid-purged=OFF: 加了--set-gtid-purged=OFF时，在会记录binlog日志，如果不加，不记录binlog日志，当做主从用了gtid时，用mysqldump备份时就要加--set-gtid-purged=OFF，否则你在主上导入恢复了数据，主没有了binlog日志，同步则不会被同步。<br/>

# mysqldump 导入表数据 <br/>
mysql> `use sbtest3;` <br/>
mysql> `source /home/sdbadmin/mysqldump1112/in_shorturl_info_bak_20w.sql;` <br/>
mysql> `source /home/sdbadmin/mysqldump1112/in_shorturl_info_bak_1400w.sql;` <br/>


# select ... into outfile CSV格式 <br/>
mysql> `select * from in_shorturl_info limit 10,30000000 into outfile '/home/sdbadmin/mysqldump1112/in_shorturl_info_csv'`  <br/>
    -> `fields terminated by ','  enclosed by '"'` <br/>
    -> `lines terminated by '\r\n';` <br/>
	
# 导入CSV <br/>
如果报load data 命令不存在， 加入 --local-infile 登录 <br/>
`mysql --local-infile=1 -uroot -p` <br/>
mysql> `load data local infile '/home/sdbadmin/mysqldump1112/in_shorturl_info_csv' into table in_shorturl_info2  fields terminated by ',' enclosed by '"' lines terminated by '\r\n' ; `<br/>
如果指定local关键字，则表明从客户主机读文件；如果local没有指定，文件必须位于服务器上。 <br/>


_每个load data 都是一个事务，要占用和保留足够的回滚空间，大表导入需要使用其他快速工具，如某杉sdbimprt导入csv_ <br/>


==某杉== <br/>
`nohup sdbimprt --hosts=x.x.x.x:yyyy -u sdbadmin -w sdbadmin --type=csv -j 24 --file='/home/sdbadmin/mysqldump1112/in_shorturl_info_csv' \`
`-c sbtest3 -l in_shorturl_info3 -e ',' -r '\r\n'  --extra true -a '"' -n 10000 --recordsmem 512 --trim both --coord false \`
`--fields='id int , lurl string default "", surl string default""' &` <br/>