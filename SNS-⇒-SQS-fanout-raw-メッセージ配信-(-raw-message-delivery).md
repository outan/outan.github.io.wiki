### 目的
S3  ⇒SQS1 ⇒ lambda1 の構造を以下に変更  


S3 ⇒ SNS ⇒SQS1 ⇒ lambda1    
　　　　　　⇒SQS2⇒ lambda2


が、従来のパターンでlambda関数は正常に稼働できましたが、
fanoutパターンに変更すると、以下のエラーが発生
```
2019-08-14T07:05:51.724Z	e7574f63-0e1d-54cd-b077-1aaebb1ca53e	SQS message 5df54d45-20a9-4fe6-a232-8fb171cdfdf8: "{\n \"Type\" : \"Notification\",\n \"MessageId\" : \"ab13a17f-4203-5dbb-9973-f4b2f70fd9e8\",\n \"TopicArn\" : \"arn:aws:sns:ap-northeast-1:451463992757:s3_media_contents\",\n \"Subject\" : \"Amazon S3 Notification\",\n \"Message\" : \"{\\\"Records\\\":[{\\\"eventVersion\\\":\\\"2.1\\\",\\\"eventSource\\\":\\\"aws:s3\\\",\\\"awsRegion\\\":\\\"ap-northeast-1\\\",\\\"eventTime\\\":\\\"2019-08-14T07:05:47.930Z\\\",\\\"eventName\\\":\\\"ObjectCreated:Copy\\\",\\\"userIdentity\\\":{\\\"principalId\\\":\\\"AWS:AIDAIGJJW2Q55CPI3FMSO\\\"},\\\"requestParameters\\\":{\\\"sourceIPAddress\\\":\\\"114.156.1.64\\\"},\\\"responseElements\\\":{\\\"x-amz-request-id\\\":\\\"FC12FE8CA4193022\\\",\\\"x-amz-id-2\\\":\\\"eq7o6BtKntS4GqBn0r/ddJPNSsSAN2/wI1GCn7LTnWciGuD73343PTIi0gTTo8w9Nl6B4zwuyXs=\\\"},\\\"s3\\\":{\\\"s3SchemaVersion\\\":\\\"1.0\\\",\\\"configurationId\\\":\\\"s3_media_contents_to_sns\\\",\\\"bucket\\\":{\\\"name\\\":\\\"entrance-nexway\\\",\\\"ownerIdentity\\\":{\\\"principalId\\\":\\\"A1P6FR0K139OOQ\\\"},\\\"arn\\\":\\\"arn:aws:s3:::entrance-nexway\\\"},\\\"object\\\":{\\\"key\\\":\\\"original/20190814_1800054_DA04-03.mkv\\\",\\\"size\\\":2925443,\\\"eTag\\\":\\\"9a20210b34b65e970e91145e3de3fe6e\\\",\\\"sequencer\\\":\\\"005D53B2CBB0296EB8\\\"}}}]}\",\n \"Timestamp\" : \"2019-08-14T07:05:48.065Z\",\n \"SignatureVersion\" : \"1\",\n \"Signature\" : \"YGdlRI+TXVkr0jyoSEbm9Bj3aEGFp22MV+O2snBjNqpqTBFw+cPBbR/LhDIHugo7EAaLZO2u14Y5USFkerZTHx9f1MWI+yncRqdNS3mu1lfzDu9hSq1ZVZyTJbyw1iRCtmkzYDelUXrObEHrtMQ19ZdzacK19iq7CQtj/FF3jT1shndOhIcSJ3Htqonk166pfgbBi8ROHOKxZFe9ZbwvEgMOZk3NIl6Me3SQj6FS4ueiMr1zU2y9LSEowKuO8i5zNVk+iYjWSAREPow+fIkhN0dObbx4Gt28J7Qk1X0DrNgke5kaHMXQk9GK/BVnt5nKNxPyRcZsoQ3mZMNRurIqxw==\",\n \"SigningCertURL\" : \"https://sns.ap-northeast-1.amazonaws.com/SimpleNotificationService-6aad65c2f9911b05cd53efda11f913f9.pem\",\n \"UnsubscribeURL\" : \"https://sns.ap-northeast-1.amazonaws.com/?Action=Unsubscribe&SubscriptionArn=arn:aws:sns:ap-northeast-1:451463992757:s3_media_contents:e49feabe-d6ff-4b6f-8679-cfcd9d03d77d\"\n}"
2019-08-14T07:05:51.744Z	e7574f63-0e1d-54cd-b077-1aaebb1ca53e	TypeError: Cannot read property '0' of undefined
at exports.handler (/var/task/index.js:12:52)

```

### 原因
s3⇒SQSのイベント と S3⇒SNS⇒SQS のメッセージフォーマットが変わった。

### 解決策
SNS topicをsubscibeするsqsを設定する時に、[Enable raw message delivery] optionを有効にする

![image](https://user-images.githubusercontent.com/1635306/63004099-908c1100-beb4-11e9-9d4f-e0e9afc5885c.png)

https://docs.aws.amazon.com/ja_jp/sns/latest/dg/sns-large-payload-raw-message-delivery.html    
`Amazon SQS エンドポイントに対する raw メッセージ配信を有効にすると、Amazon SNS メタデータは含まれず、発行されたメッセージはサブスクライブされた Amazon SQS エンドポイントにそのまま配信されます。`