# cloudwatch get-metric-statistics cli
https://dev.classmethod.jp/cloud/aws/sugano-003-s3/

```
#!/bin/sh
 
# デフォルトリージョンを指定
REGION="ap-northeast-1"
 
# 集計開始日時
start_time="2019-08-16T00:00:00Z"
# 集計終了日時
end_time="2019-08-16T23:59:59Z"
# 集計単位
period=86400 #1日
 
# アクセスキー等をexport
export AWS_ACCESS_KEY_ID=【アクセスキー】
export AWS_SECRET_ACCESS_KEY=【シークレットアクセスキー】
export AWS_DEFAULT_REGION=${REGION}
 
echo "　●バケット別のデータ保存量"
 
# バケット一覧を取得
bucket_name_list=(`aws s3 ls | sed -E 's/[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2} //g'`)
 
# バケット名の配列でループ
for bucket_name in ${bucket_name_list[@]}
do
  # バケットのリージョン情報を取得
  region_info=`aws s3api get-bucket-location --bucket ${bucket_name}`
  # バケットのリージョン名を取得
  region_name=`echo ${region_info} | jq -r '.LocationConstraint'`
 
  # us-east-1の場合、nullが返ってくるので上書き
  if [ ${region_name} == null ]
  then
    region_name="us-east-1"
  fi
 
  # eu-west-1の場合、EUが返ってくるので上書き
  if [ ${region_name} == "EU" ]
  then
    region_name="eu-west-1"
  fi
 
  # バケット指定で容量を取得
  bucket_size_info=`aws cloudwatch get-metric-statistics --region ${region_name} --namespace AWS/S3 --metric-name BucketSizeBytes --dimensions Name=BucketName,Value=${bucket_name} Name=StorageType,Value=StandardStorage --statistics Sum --start-time ${start_time} --end-time ${end_time} --period ${period}`
 
  # バケットの容量を取得
  bucket_size=`echo ${bucket_size_info} | jq -r '.Datapoints[].Sum'`
  # 単位をMBに
  unit="MB"
  bucket_size=`echo "scale=2; ${bucket_size} / 1024 / 1024" | bc`
  # 小数点以下の場合は0を付ける
  bucket_size=`echo ${bucket_size} | sed -E 's/^[.]/0./'`
 
  # 1024MB以上だったら単位をGBに
  if [ `echo "${bucket_size} >= 1000" | bc` == 1 ]
  then
    unit="GB"
    bucket_size=`echo "scale=2; ${bucket_size} / 1024" | bc`
  fi
 
  # バケット名と使用量を表示
  echo "　　${bucket_name}：${bucket_size}${unit}"
 
done
```

### バケット一覧を取得する部分：
以下の２つの方法ある:
```
bucket_name_list=(`aws s3 ls | sed -E 's/[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2} //g'`)

bucket_name_list=`aws s3 ls | awk '{print $3}'`
```

```
$ bash getAllBucketSize.sh
　$ bash getAllBucketSize.sh
　●バケット別のデータ保存量
　　elasticbeanstalk-ap-northeast-1-451463992757：26.97MB
　　entrance-nexway：176.47GB
　　kasumi-dev：5308.51GB
　　lambda-source-kasumi：11.73MB
　　nex-cloudtrail：383.81MB
　　osaka-20190209：63.10GB
(standard_in) 1: parse error
　　outantest：MB
　　outanwangobjectlocktest：1.46MB
　　rekognition-video-mozo：291.50GB
　　sampleauth-outan：0.02MB
　　scorer：27.71GB
　　takeya：10.95MB
```
outantestバケットは指定した期間にdatapointが存在していなかったので、　${bucket_size} / 1024 / 1024などの計算でエラーが発生した。

### bucket_sizeの修正：
bucket_size取得後、nullの場合は、0に置き換える処理を追加

```
bucket_size=`echo $bucket_size_info | jq -r '.Datapoints[].Sum'
if [ -z "$bucket_size" ];then
　bucket_size=0
fi
```

```
$ bash getAllBucketSize.sh
　●バケット別のデータ保存量
　　elasticbeanstalk-ap-northeast-1-451463992757：26.97MB
　　entrance-nexway：176.47GB
　　kasumi-dev：5308.51GB
　　lambda-source-kasumi：11.73MB
　　nex-cloudtrail：383.81MB
　　osaka-20190209：63.10GB
　　outantest：0MB
　　outanwangobjectlocktest：1.46MB
　　rekognition-video-mozo：291.50GB
　　sampleauth-outan：0.02MB
　　scorer：27.71GB
　　takeya：10.95MB
```

### start_timeとend_timeを修正
```
#start_time="2019-08-16T00:00:00Z"
# 集計終了日時
#end_time="2019-08-16T23:59:59Z"
```

```
now=$(date +%s)
start_time=`echo "$now - 86400" | bc`
end_time=$now
```

```
$ bash getAllBucketSize.sh
　●バケット別のデータ保存量
　　elasticbeanstalk-ap-northeast-1-451463992757：0MB
　　entrance-nexway：177.03GB
　　kasumi-dev：5503.17GB
　　lambda-source-kasumi：11.73MB
　　nex-cloudtrail：383.59MB
　　osaka-20190209：63.10GB
　　outantest：0MB
　　outanwangobjectlocktest：1.46MB
　　rekognition-video-mozo：132.82GB
　　sampleauth-outan：0.02MB
　　scorer：27.71GB
　　takeya：0MB
```

※start_time=`echo "$now - 86400" | bc`の部分は24時間以上に指定する場合は、  
同じbucketは複数のdatapointを取得する場合は、上記のプログラムはエラーが発生する。  
(bucket_sizeには同じ数字が複数があり、以下の計算にエラーが発生)  
${bucket_size} / 1024 / 1024 や　${bucket_size} >= 1000  

### start_timeとend_timeを修正
https://hacknote.jp/archives/37778/
```
start_time=`date -d "1 day ago" "+%Y-%m-%dT00:00:00Z"`
end_time=`date "+%Y-%m-%dT00:00:00Z"`
```
macbookではエラーになり、ubuntuでは問題。


# python bot S3 回帰的に計算
## bot2
https://gist.github.com/robinkraft/2667939
```
$ cat getAllBucketSize.py
import boto
import boto.s3.connection
conn = boto.connect_s3()
for bucket in conn.get_all_buckets():
  name = bucket.name
  total_size = 0
  for key in bucket:
    total_size += key.size / 1024 /1024
  unit = "MB"
  if total_size > 1024:
    total_size = total_size /1024
    unit = "GB"
  print("Bucket Name:" ,name, "Size: ",round(total_size,1) ,unit)
```

```
$ time python getAllBucketSize.py
Bucket Name: elasticbeanstalk-ap-northeast-1-451463992757 Size:  0 MB
Bucket Name: entrance-nexway Size:  176.6 GB
Bucket Name: kasumi-dev Size:  5524.5 GB
Bucket Name: lambda-source-kasumi Size:  11.7 MB
Bucket Name: nex-cloudtrail Size:  370.9 MB
Bucket Name: osaka-20190209 Size:  61.9 GB
Bucket Name: outantest Size:  0 MB
Bucket Name: outanwangobjectlocktest Size:  1.5 MB
Bucket Name: rekognition-video-mozo Size:  132.1 GB
Bucket Name: sampleauth-outan Size:  0.0 MB
Bucket Name: scorer Size:  27.7 GB
Bucket Name: takeya Size:  692.1 MB

real	5m9.744s
user	0m41.662s
sys	0m4.853s
```

## bot3
https://qiita.com/oliverSI_/items/f1feb27881eace14c716

https://boto3.amazonaws.com/v1/documentation/api/latest/guide/collections.html
```
$ cat getAllBucketSizeBot3.py
import boto3

s3 = boto3.resource('s3')

for bucket in s3.buckets.all():
  bucket_size = 0
  for object in bucket.objects.all():
    bucket_size += object.size /1024 /1024
  unit = "MB"
  if bucket_size > 1024:
    bucket_size = bucket_size / 1024
    unit = "GB"
  print("Bucket Name:" ,bucket.name, "Size: ",round(bucket_size,2) ,unit)
```

```
$ time python getAllBucketSizeBot3.py
Bucket Name: elasticbeanstalk-ap-northeast-1-451463992757 Size:  0 MB
Bucket Name: entrance-nexway Size:  176.59 GB
Bucket Name: kasumi-dev Size:  5527.77 GB
Bucket Name: lambda-source-kasumi Size:  11.74 MB
Bucket Name: nex-cloudtrail Size:  371.04 MB
Bucket Name: osaka-20190209 Size:  61.86 GB
Bucket Name: outantest Size:  0 MB
Bucket Name: outanwangobjectlocktest Size:  1.46 MB
Bucket Name: rekognition-video-mozo Size:  132.12 GB
Bucket Name: sampleauth-outan Size:  0.03 MB
Bucket Name: scorer Size:  27.68 GB
Bucket Name: takeya Size:  692.08 MB

real	7m30.298s
user	2m51.690s
sys	0m6.368s
```

# python + cloudwatch metrics
https://boto3.amazonaws.com/v1/documentation/api/latest/guide/cw-example-metrics.html
```
$ cat getAllBucketSizeCloudwath.py
import boto3

# Create CloudWatch client
cloudwatch = boto3.client('cloudwatch')

# List metrics through the pagination interface
paginator = cloudwatch.get_paginator('list_metrics')
for response in paginator.paginate(Dimensions=[{'Name': 'BucketName', 'Value': 'entrance-nexway'},{'Name': 'StorageType','Value': 'GlacierObjectOverhead'}],
                                   MetricName='BucketSizeBytes',
                                   Namespace='AWS/S3'):
    print(response['Metrics'])
```
動作は未確認

