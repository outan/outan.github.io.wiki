http://mgi.hatenablog.com/entry/2017/07/15/201142

インスタンスタイプ変更によるダウンタイムは 3 ~ 5 分程度
* sigle instaceの場合は、ダウンタイムが発生する
* Multi-AZ のフェイルオーバーのタイミングでダウンタイムが発生する
* この時間は DB にアクセス出来ないため、メンテナンス時間を設けることを推奨

※ストレージタイプの変更General Purpose(SSD) -> Provisioned IOPS(SSD) だとダウンタイムは発生しない。


手動で、RDSコンソール上でDBタイプ変更できた。
* 変更前： db.r5.large
* 変更後： db.t3.micro
* **Endpoint自体は変わらない。**


### ダウンタイムを計測
```
$ cat rdsdowntime.sh
while true; do
  mysqladmin ping -h dbendpoint -u kasumi_user  -ppassword
  date
  sleep 5
  echo "---------"
done
```


```
mysqladmin: [Warning] Using a password on the command line interface can be insecure.
mysqld is alive
2019年 8月21日 水曜日 14時26分30秒 JST
---------
mysqladmin: [Warning] Using a password on the command line interface can be insecure.
mysqladmin: connect to server at '...' failed
error: 'Can't connect to MySQL server on '...' (61)'
Check that mysqld is running on ... and that the port is 3306.
You can check this by doing 'telnet ... 3306'
2019年 8月21日 水曜日 14時26分35秒 JST

......

mysqladmin: connect to server at '...' failed
error: 'Can't connect to MySQL server on '...' (60)'
Check that mysqld is running on ... and that the port is 3306.
You can check this by doing 'telnet ... 3306'
2019年 8月21日 水曜日 14時30分42秒 JST
---------
mysqladmin: [Warning] Using a password on the command line interface can be insecure.
mysqld is alive
2019年 8月21日 水曜日 14時30分48秒 JST
```
* 切断：  14時26分35秒
* 再接続：14時30分48秒
