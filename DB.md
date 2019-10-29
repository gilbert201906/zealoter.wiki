1.DATETIME和TIMESTAMP都可以存储相同的数据类型：时间和日期，精确到秒，然而TIMESTAMP只使用DATETIME一半的存储空间，并且会根据时区变化，
  具有特殊的自动更新能力，另一方面TIMESTAMP允许的时间范围要小得多

2.BLOB存储的是二进制数据，没有排序规则或字符集；TEXT类型有字符集和排序规则

3.mysql除了asc，desc进行排序，还可以通过ORDER by field 进行自定义排序
  https://blog.csdn.net/u013162322/article/details/80795264

4.mysql通过查看binlog
  a.确定服务开启了binlog，mysql配置文件配置好log-bin="日志名称"  binlog-format=Row
  b.通过mysqlbinlog工具查看指定目录下的日志
    eg:mysqlbinlog --base64-output=decode-rows -v mysql-bin.000002

    恢复数据：
    mysqlbinlog --no-defaults --stop-position="352" 路径\mysql-bin.000002 |mysql -uroot -p DB名称

    导出binlog日志为文本：
    mysqlbinlog --base64-output=DECODE-ROWS -v mysql-bin.000435 > 路径/log.txt;
  