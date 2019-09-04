`/etc/my.cnf.d` とかその辺に以下のファイルを追加。

`99-additional.cnf`

```
[mysqld]
slow_query_log = 1
slow_query_log_file = /var/log/mysql/mysql-slow.log
long_query_time = 0.1
log-queries-not-using-indexes
```

確認

```
mysql> show variables like '%slow%';
```


## 参考

* https://gomiba.co.in/blog/archives/2220