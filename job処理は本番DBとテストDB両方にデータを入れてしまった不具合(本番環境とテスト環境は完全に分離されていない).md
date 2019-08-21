### 現象：
エントランスの１時間の動画４分割して、テスト環境(entrance-bucket)にアップロードしたら、
なぜか本番DBとテストDBそれぞれ２つのレコードが作られてしまった。

### 処理ワークフロー
![image](https://user-images.githubusercontent.com/1635306/63419702-38b75200-c440-11e9-9cda-3f4aceea9dd7.png)

### 原因
本番環境とテスト環境は完全に分離されていない。
* bucket: 　分けている
* SNSとSQS：　共通
* lambda：  version/ aliasにより、本番とテストを区別する。

bucketが分けれているのですが、SNSとSQSは共通に利用されているから、
SQSからlambdaを起動させる時に、 lambda側 Batch sizeを1に設定したので、同時に４つのsqs messageが生成されている場合は、
テスト環境用のlambdaは処理しきれず、本番用のlambdaも呼ばれてしまった。

### 対応方法
SNSｔもSQSも本番用とテスト環境用に分ける。

