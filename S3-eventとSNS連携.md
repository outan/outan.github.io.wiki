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