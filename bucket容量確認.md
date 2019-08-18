https://www.magtranetwork.com/aws/check_s3_total_objects_size_and_number.html

Amazon S3に保存されているバケット毎ののオブジェクト容量、オブジェクト数を知る方法は大きく分けて下記の2つの方法があります。

* CloudWatchのメトリクスであるS3ストレージメトリクスのBucketSizeBytes、NumberOfObjectsを参照する。
* AWS CLIでS3のバケット配下のオブジェクトに対して再帰的に容量と数を集計する。

ただ、CloudWatchのメトリクスは自動的に集計してくれるというメリットの一方で1日に1回の集計結果しか表示されないというデメリットがあるため、リアルタイムで容量やオブジェクト数を知りたい場合は使用できません。



https://serverfault.com/questions/84815/how-can-i-get-the-size-of-an-amazon-s3-bucket

## aws s3 ls
```
aws s3 ls s3://bucketnanme --recursive --human-readable --summarize
This is the output you get:

2016-05-17 00:28:14    0 Bytes folder/
2016-05-17 00:30:57    4.7 KiB folder/file.jpg
2016-05-17 00:31:00  108.9 KiB folder/file.png
2016-05-17 00:31:03   43.2 KiB folder/file.jpg
2016-05-17 00:31:08  158.6 KiB folder/file.jpg
2016-05-17 00:31:12   70.6 KiB folder/file.png
2016-05-17 00:43:50   64.1 KiB folder/folder/folder/folder/file.jpg

Total Objects: 7

   Total Size: 450.1 KiB

```
--summarizeを付けたら、最後にtoal sizeが表示されますが、大量のobjectのあるbucketは全部のobjectが表示されて、
時間もかかるし、画面が大量のログが出力されてしまう。

## aws s3 ls + Total Sizeをgrepする
```
s3list=`aws s3 ls | awk  '{print $3}'`
for s3dir in $s3list
do
    echo $s3dir
    aws s3 ls "s3://$s3dir"  --recursive --human-readable --summarize | grep "Total Size"
done
```


## aws s3 ls + awk
```
time  aws s3 ls s3://takeya --recursive | awk 'BEGIN {total=0}{total+=$3}END{print total/1024/1024" MB"}'
4423.75 MB

 getBucketSize.sh+                                                                         < buffers
real	7m47.370s
user	2m47.882s
sys	0m8.447s
```

## s4cmd
https://github.com/bloomreach/s4cmd
```
s4cmd du [path]

Get the size of the given directory.

Available parameters:

-r/--recursive: also add sizes of sub-directories recursively.

```
```
pip install s4cmd
time s4cmd du -r s3://takeya
[1 task(s) completed, 1 remaining, 32 thread(s)]
534195933       s3://takeya/aliveMonitor/
1003580000	s3://takeya/logs/
725701199	s3://takeya/takeya02/
1006884784	s3://takeya/takeya02_omron_dynamoDB/
1368279956	s3://takeya/takeya_old/
7	s3://takeya/outantest.txt

real	7m51.325s
user	2m31.766s
sys	0m6.413s
```

## cloudwatch
### cloudwatch cli
```
cat getBucketSize.sh
bucket=$1
region=$2
now=$(date +%s)
aws cloudwatch get-metric-statistics --namespace AWS/S3 --start-time "$(echo "$now - 604800" | bc)" --end-time "$now" --period 604800 --statistics Average --region $region --metric-name BucketSizeBytes --dimensions Name=BucketName,Value="$bucket" Name=StorageType,Value=GlacierStorage

bash getBucketSize.sh takeya us-west-2
{
    "Label": "BucketSizeBytes",
    "Datapoints": [
        {
            "Timestamp": "2019-08-10T07:12:00Z",
            "Average": 4682679138.0,
            "Unit": "Bytes"
        }
    ]
}
```
最初は--period 86400(一日間)で試したが、以下のようにdatapointが取得されていなかった。GUIで確認したところで、なぜか土日？では取得しないのか？
{
    "Label": "BucketSizeBytes",
    "Datapoints": []
}


start_timeとend_timeを以下のように修正したほうが良さそう。  
https://hacknote.jp/archives/37778/

```
start_time=`date -d "1 day ago" "+%Y-%m-%dT00:00:00Z"`
end_time=`date "+%Y-%m-%dT00:00:00Z"`
```
macbookではエラーになり、ubuntuでは問題ない。  
**macbook**
```
$ start_time=`date -d "1 day ago" "+%Y-%m-%dT00:00:00Z"`
usage: date [-jnRu] [-d dst] [-r seconds] [-t west] [-v[+|-]val[ymwdHMS]] ...
            [-f fmt date | [[[mm]dd]HH]MM[[cc]yy][.ss]] [+format]
```

**ubuntu:**
```
$ start_time=`date -d "1 day ago" "+%Y-%m-%dT00:00:00Z"`
$ end_time=`date "+%Y-%m-%dT00:00:00Z"`
$ echo $start_time
2019-08-17T00:00:00Z
$ echo $end_time
2019-08-18T00:00:00Z
```

### cloudwatch GUI
やはりGUIで一目瞭然、StorageTypeごとの容量も確認できる。
![image](https://user-images.githubusercontent.com/1635306/63208116-641e0200-c10b-11e9-8930-45f4858dd395.png)

バケットの容量を計算するにはstorageType毎に容量を取得する必要がある。  
バケットの中のファイル数は--metric-name NumberOfObjects Name=StorageType,Value=AllStorageTypesで取得できる。