## インストール手順

```
apt-get install redis
```

立ち上げに失敗する場合、以下を試す。

```
vim /etc/redis/redis.conf
```

```
- bind 127.0.0.1 ::1
+ bind 127.0.0.1
```

```
systemctl restart redis-server
```

忘れないうちに enable しておこう。

```
systemctl enable redis-server
```

## 設定

参考 URL（随時追加）

* https://qiita.com/morrr/items/26dbdd87df03315fa680
