### 目的：
https://recipe.kc-cloud.jp/archives/9893  
タグ機能を使って請求分配をする


AWS リソースグループ でサポートされているリソース  
https://docs.aws.amazon.com/ja_jp/ARG/latest/userguide/supported-resources.html


Amazon CloudWatch LogsのAWS::Logs::LogGroupも対象。

log-groupにtagをつけるにはどうやらweb concoleからはできないようです。

### ロググループの一覧を確認
https://blue21neo.blogspot.com/2018/02/lambda-aws-cli.html  

```
$ aws logs describe-log-groups --output text
LOGGROUPS	arn:aws:logs:ap-northeast-1:451463992757:log-group:/aws/elasticbeanstalk/ebWordpress-outan/var/log/eb-activity.log:*	1520488206166	/aws/elasticbeanstalk/ebWordpress-outan/var/log/eb-activity.log	0	7	0
LOGGROUPS	arn:aws:logs:ap-northeast-1:451463992757:log-group:/aws/elasticbeanstalk/ebWordpress-outan/var/log/httpd/access_log:*	1520488206105	/aws/elasticbeanstalk/ebWordpress-outan/var/log/httpd/access_log	0	7	0
LOGGROUPS	arn:aws:logs:ap-northeast-1:451463992757:log-group:/aws/elasticbeanstalk/ebWordpress-outan/var/log/httpd/error_log:*	1520488206008	/aws/elasticbeanstalk/ebWordpress-outan/var/log/httpd/error_log	0	7	0
LOGGROUPS	arn:aws:logs:ap-northeast-1:451463992757:log-group:/aws/kinesisfirehose/takeya-iot-elasticserch:*	1516877912685	/aws/kinesisfirehose/takeya-iot-elasticserch	0		4525
LOGGROUPS	arn:aws:logs:ap-northeast-1:451463992757:log-group:/aws/lambda/GetUpdatedS3objectWritetoRDS:*	1561905857497	/aws/lambda/GetUpdatedS3objectWritetoRDS	0		595405
LOGGROUPS	arn:aws:logs:ap-northeast
```

### Lists the tags for the specified log group.
```
$ aws logs list-tags-log-group --log-group-name /aws/lambda/getMetadataFromOriginalObjectAndWriteItToNewObject
{
    "tags": {}
}
```

### Adds or updates the specified tags for the specified log group.
```
$ aws logs tag-log-group --log-group-name /aws/lambda/getMetadataFromOriginalObjectAndWriteItToNewObject --tags project=kasumi

$ aws logs list-tags-log-group --log-group-name /aws/lambda/getMetadataFromOriginalObjectAndWriteItToNewObject
{
    "tags": {
        "project": "kasumi"
    }
}
```