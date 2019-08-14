### AWS上のネットワーク：
* VPC    
ELBやRDSなど：　それら自体はVPC内で稼働しているが、実際にアクセスするにはインターネットへの名前解決が必要。
* VPC以外(インターネット)：S3, Cloudwatch、dynamoDBなどはAWSのサービスのほとんどはインターネットで稼働している。

### 1. ec2からS3, dyanomodbへアクセスするに必要な条件
1. ネットワーク関連
    1. インターネットにアクセスできる
        * ec2自体はpublic subenetに配置している(IGW経由でインターネット接続)
        * ec2はprivate subnetに配置ている場合は、他のpublic subnetのNAT gatewayを利用してもよい。 
    2. インターネットにアクセスさせずにVPC endpointを利用    
       EC2 から S3 へ接続する際にIGWや NAT ゲートウェイが不要となります。    
       https://dev.classmethod.jp/cloud/aws/sugano-031-vpc-endpoint-to-s3/

2. AWSの何ら化のcredential情報を持っている
    * AWSのpublic key情報はec2に保持⇒　よくないパターン
    * AWS roleをec2 instaceに紐付ける

### 2. lambdaからS3, dyanomodbへアクセスするに必要な条件
https://qiita.com/ijin/items/94c0bc4b8f6f5e77a591   
1. ネットワーク関連
 
    1. インターネットにアクセスできる    
        * lambda自体はpublic subenetに配置している(IGW経由でインターネット接続)     ⇒NG

``` 
The ENIs that AWS Lambda creates do not have public Internet access. Therefore, even if you have an Internet gateway attached to your VPC, your Lambda function will not be able to access the Internet.
```

* lambdaはprivate subnetに配置ている場合は、他のpublic subnetのNAT gatewayを利用してもよい。    
 
    2. インターネットにアクセスさせずにVPC endpointを利用 
    * Lambdaと**同一リージョン**のs3 bucketに限定される。   
    * s3やdynomodb以外のインターネット越しの外部リソースにはアクセスできない

2. AWSの何ら化のcredential情報を持っている
    * AWSのpublic key情報はlambdaに保持⇒　できない？
    * AWS roleをlambdaに紐付ける
