1. SNSトピック作成
2. S3 bucket event作成すると、以下のエラーが発生
![image](https://user-images.githubusercontent.com/1635306/63000112-54a07e00-beab-11e9-931a-e80e17563766.png)

3. SNS topic access policy(defalut)
```
{
  "Version": "2008-10-17",
  "Id": "__default_policy_ID",
  "Statement": [
    {
      "Sid": "__default_statement_ID",
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": [
        "SNS:GetTopicAttributes",
        "SNS:SetTopicAttributes",
        "SNS:AddPermission",
        "SNS:RemovePermission",
        "SNS:DeleteTopic",
        "SNS:Subscribe",
        "SNS:ListSubscriptionsByTopic",
        "SNS:Publish",
        "SNS:Receive"
      ],
      "Resource": "arn:aws:sns:ap-northeast-1:451463992757:s3_media_contents",
      "Condition": {
        "StringEquals": {
          "AWS:SourceOwner": "451463992757"
        }
      }
    }
  ]
}
```

conditionの部分にArnLikeを追加しても解決できない。
```
"Condition": {
  "StringEquals": {
    "AWS:SourceOwner": "451463992757"
  },
  "ArnLike": {
    "AWS:SourceArn": "arn:aws:s3:*:*:*"
  }
}
```

SourceOwnerの部分に削除したら解決できた。⇒SourceOwnerがあるとなぜかだめでしょうか。原因はよくわからん。
```
"Condition": {
  "ArnLike": {
    "AWS:SourceArn": "arn:aws:s3:*:*:*"
  }
}
```

https://confrage.jp/javaからs3にアップロードしてsnsを使ってメールを送信/

https://forums.aws.amazon.com/thread.jspa?threadID=229533

https://dev.classmethod.jp/cloud/aws/crossaccount-lambda-subscribing-sns-topic/