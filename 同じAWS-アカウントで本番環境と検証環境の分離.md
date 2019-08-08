![image](https://user-images.githubusercontent.com/1635306/60952816-ebbb6880-a336-11e9-80c1-27fff9bc3f57.png)
# 上記の構成図のパーツを本番環境と検証環境を分離する

* S3: 本番用バケットと検証環境用バケットをそれぞれ作成
* Lambda:  alias (production,  dev)
* SQS:  本番用と検証用を分ける
* mediaConvert: 別々のjob templateを用意

## Cloudwath Event:
ruleのevent patternでターゲットを振り分けしようとかんがえている。
https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/events/CloudWatchEventsandEventPatterns.html

これだけでは本番用eventなのか、検証用のeventなのかは区別できない。
```
{
  "source": [
    "aws.mediaconvert"
  ],
  "detail": {
    "status": [
      "COMPLETE"
    ],
  }
}
```

```
・マッチングは厳密（文字単位）であり、大文字の小文字化など文字列の正規化は行われません。
・値、つまり、引用符で囲まれた文字列、数字、引用符で囲まれていないキーワード（true、false、null）は JSON 形式のルールに従ってマッチングが調べられます。

```
mediaconvertのsample eventの中身：
```
{
  "version": "0",
  "id": "ff855457-96e9-59f7-dfc9-f3688a3f5276",
  "detail-type": "MediaConvert Job State Change",
  "source": "aws.mediaconvert",
  "account": "123456789012",
  "time": "2017-11-29T18:57:23Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:mediaconvert:us-east-1:123456789012:jobs/123456789012-smb6o7"
  ],
  "detail": {
    "timestamp": 1511981843037,
    "accountId": "123456789012",
    "queue": "arn:aws:mediaconvert:us-east-1:123456789012:queues/Default",
    "jobId": "123456789012-smb6o7",
    "status": "ERROR",
    "userMetadata": {},
    "outputGroupDetails": [
      {
        "outputDetails": [
          {
            "durationInMs": 10010,
            "videoDetails": {
              "widthInPx": 1280,
              "heightInPx": 720
            }
          }
        ]
      }
    ]
  }
```

resourcesの部分がありますが、それはjobのarnになり、jobテンプレートは区別できないようです。

### 解決方法
#### １．queueで区別
本番環境用のqueueと検証環境用のqueueを独立させる
#### 2.userMetadataで区別
** shop_id: **
* 検証用:3
* 本番用:1,2,...    
⇒この方法は今後他店舗展開する場合、shop_idが増えて、いちいち全部こちらに記入する必要があり、メンテナンス性はよくない。    
(正規表現などが対応できればよいけど、対応できないようです。)
```
{
  "source": [
    "aws.mediaconvert"
  ],
  "detail": {
    "status": [
      "COMPLETE"
    ],
    "userMetadata": {
      "shop_id": [
        "1",
        "2"
      ]
    }
  }
}
```
※ userMetadataにstageの環境情報を設置する案もありますが、新しいmetadataを入れる必要があるので、手間かかる。    
https://docs.aws.amazon.com/ja_jp/mediaconvert/latest/ug/tagging-jobs.html

### 結論
queueで区別したほうが運用的に楽です。
今後、検証環境と本番環境を別々のAWSアカウントで運用する場合は、こちらの方法も楽になりそうです。

