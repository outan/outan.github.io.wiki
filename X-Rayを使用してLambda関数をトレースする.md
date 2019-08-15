# アクティブトレースを有効
Lambdaの画面で「アクティブトレースを有効にします」というチェックボックスをON（チェック）にして保存するだけ。
⇒ただlambda関数全体の開始～終了を計測しているだけですね。


# AWSのサービスも計測する：X-Ray SDKを利用

## python:
https://qiita.com/ykarakita/items/6e117c4d13d042836bcb
```
from aws_xray_sdk.core import patch
patch(['boto3'])
```
あるいは
```
from aws_xray_sdk.core import patch_all
patch_all()
```
対象ライブラリ
* -botocore, boto3
* -requests
* -sqlite3
* -mysq-connector-python

## node.js:
https://dev.classmethod.jp/cloud/x-ray-lambda-report/

AWSのサービスをトレースするだけなら、aws-xray-sdk-coreでaws-sdkをラップするだけです。
```
const AWSXRay = require('aws-xray-sdk-core');
var AWS = AWSXRay.captureAWS(require('aws-sdk'));
```

# AWS以外のサービスも計測する
## python
https://qiita.com/ykarakita/items/6e117c4d13d042836bcb

```
from aws_xray_sdk.core import xray_recorder
xray_recorder.begin_subsegment('response hello')
処理
xray_recorder.end_subsegment()
```

※デコレータを使う方法
デコレータを使っても同様のことができるのでこちらのほうがシンプルでいいかもしれない。
```
@xray_recorder.capture('response hello')
def hello(event, context):
    # ... some code
```

## node.js:
https://dev.classmethod.jp/cloud/x-ray-lambda-report/


### サブセグメントの生成
AWSのサービス以外をトレースしたい場合は、サブセグメントを生成して囲みます。
```
const subsegment = AWSXRay.getSegment().addNewSubsegment('Twillo');
// ここに計測したいファンクションを記述する
subsegment.close();
```
![image](https://user-images.githubusercontent.com/1635306/63073870-a3aae980-bf65-11e9-818f-4be3e7d25eb4.png)

※仕様であるかどうかはわかりませんが、複数のawaitまたがる場合は、トレースできないようです。    
トレースできる： 
```
const subsegmentMysqlQuery = AWSXRay.getSegment().addNewSubsegment('mysql_query');
const resultInsert = await connection.query(sql);
console.log(resultInsert);
subsegmentMysqlQuery.close();
```

トレースできないよう    
```
const subsegmentMysqlQuery = AWSXRay.getSegment().addNewSubsegment('mysql_query');
const resultInsert = await connection.query(sql);
console.log(resultInsert);

const resultSelect = await connection.query('SELECT * from ' + process.env['DATABASE_TABLE'] + ' where id = LAST_INSERT_ID()');
console.log('SELECT is Success!');
subsegmentMysqlQuery.close();
```