https://www.wakuwakubank.com/posts/640-aws-sam/

AWS SAM(Serverless Application Model) は、CloudFormation をサーバーレスアプリケーションで利用しやすくなるように変形したものです。ここでは、sam init で生成されるサンプルアプリケーションをもとに動作確認を行います。( API Gateway のリクエストをトリガーに、Lambda関数 が実行されます。)
# AWS SAM CLIをインストール
https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install-mac.html#serverless-sam-cli-install-mac-homebrew
```
$ brew tap aws/tap
$ brew install aws-sam-cli

$ sam --version
SAM CLI, version 0.18.0
```
追記： samをアップデート
```
brew upgrade aws-sam-cli
sam --version
SAM CLI, version 0.41.0
```

# アプリケーションの作成

```
$ sam init --runtime python3.6 --name billing
[+] Initializing project structure...

Project generated: ./billing

Steps you can take next within the project folder
===================================================
[*] Invoke Function: sam local invoke HelloWorldFunction --event event.json
[*] Start API Gateway locally: sam local start-api

Read billing/README.md for further instructions

[*] Project initialization is now complete

```

```
$ tree billing/
billing/
├── README.md
├── event.json
├── hello_world
│   ├── __init__.py
│   ├── app.py
│   └── requirements.txt
├── packaged-template.yaml
├── template.yaml
└── tests
    └── unit
        ├── __init__.py
        └── test_handler.py
```
※billingというプロジェクト名で作ったのですが、 hello_worldのsample残る。

# template.yaml(SAMテンプレート)

CodeUri プロパティへデプロイメントパッケージに含ませたいLambda関数への相対パスを指定したほうがよい。
じゃないと、lambda関数更新せず、 SAMテンプレートだけ更新する場合は、SAMテンプレートもS3のプロイメントパッケージに含まれて、 cloudformationのほうでlambda関数を更新してしまう。    
https://dev.classmethod.jp/cloud/aws/understanding-codeuri-property-and-deployment-package-in-serverless-application-model/

```
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: >
  billing

  Sample SAM Template for billing

# More info about Globals: https://github.com/awslabs/serverless-application-model/blob/master/docs/globals.rst
Globals:
  Function:
    Timeout: 3

Resources:
  HelloWorldFunction:
    Type: AWS::Serverless::Function # More info about Function Resource: https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md#awsserverlessfunction
    Properties:
      CodeUri: hello_world/
      Handler: app.lambda_handler
      Runtime: python3.6
      Events:
        HelloWorld:
          Type: Api # More info about API Event Source: https://github.com/awslabs/serverless-application-model/blob/master/versions/2016-10-31.md#api
          Properties:
            Path: /hello
            Method: get

Outputs:
  # ServerlessRestApi is an implicit API created out of Events key under Serverless::Function
  # Find out more about other implicit resources you can reference within SAM
  # https://github.com/awslabs/serverless-application-model/blob/master/docs/internals/generated_resources.rst#api
  HelloWorldApi:
    Description: "API Gateway endpoint URL for Prod stage for Hello World function"
    Value: !Sub "https://${ServerlessRestApi}.execute-api.${AWS::Region}.amazonaws.com/Prod/hello/"
  HelloWorldFunction:
    Description: "Hello World Lambda Function ARN"
    Value: !GetAtt HelloWorldFunction.Arn
  HelloWorldFunctionIamRole:
    Description: "Implicit IAM Role created for Hello World function"
    Value: !GetAtt HelloWorldFunctionRole.Arn

```

# CloudFormationについて

SAM は CloudFormationテンプレート の拡張版なので、CloudFormation の知識も必要です。
CloudFormation については下記ページで取り上げています。


# ローカルテスト
## 単体テスト：指定Lambda関数を実行( sam local invoke )
sam local invoke でLambda関数を指定して、ローカルテストを実行できます。
* lambdaのruntimeのdocker コンテナをローカルにダンロードし、稼働させる
* 指定したeventでコンテナに投げる(Test a single function by invoking it directly with a test event)
* コンテナからresposeを返す。

HelloWorldFunctionはtemplate.yaml中のResourcesで定義したので、invokeできる。
```
$ sam local invoke HelloWorldFunction --event event.json
2019-07-25 13:27:34 Invoking app.lambda_handler (python3.6)
2019-07-25 13:27:34 Found credentials in shared credentials file: ~/.aws/credentials

Fetching lambci/lambda:python3.6 Docker container image.................................................................................................................................................................................................................................................................................................................................................................................................................
2019-07-25 13:28:25 Mounting /Users/outan/workspace/aws/billing/hello_world as /var/task:ro,delegated inside runtime container
START RequestId: 98d4b1fa-0179-43ee-b01e-a15b47c76527 Version: $LATEST
END RequestId: 98d4b1fa-0179-43ee-b01e-a15b47c76527
REPORT RequestId: 98d4b1fa-0179-43ee-b01e-a15b47c76527 Duration: 9 ms Billed Duration: 100 ms Memory Size: 128 MB Max Memory Used: 19 MB

{"statusCode": 200, "body": "{\"message\": \"hello world\"}"}
```

container自体は常時起動ではないため(上記は9msしか実行していない)、doker psでは一瞬しか確認取れない(なぜかdocker ps -aでも残らないのか？)
```
docker images | ag lambci/lambda
lambci/lambda   python3.6           257629d14281        10 days ago         477MB

docker ps -a
CONTAINER ID  IMAGE                    COMMAND                  CREATED       STATUS        PORTS                                      NAMES
954f83992030  lambci/lambda:python3.8  "/var/rapid/init --b…"   1 second ago  Created   objective_hermann
```

## 総合テスト：ローカルAPI Gateway利用( sam local start-api )
SAM CLI can also emulate your application's API  
sam local invokeでもlambdaを単体テストできるけど、総合テストをするためにローカルのAPI gatewayを利用する  
sam local start-api を実行すると、ローカル上でAPI Gatewayを起動できます。
```
$sam local start-api
2019-07-25 14:03:40 Mounting HelloWorldFunction at http://127.0.0.1:3000/hello [GET]
2019-07-25 14:03:40 You can now browse to the above endpoints to invoke your functions. You do not need to restart/reload SAM CLI while working on your functions, changes will be reflected instantly/automatically. You only need to restart SAM CLI if you update your AWS SAM template
2019-07-25 14:03:40  * Running on http://127.0.0.1:3000/ (Press CTRL+C to quit)
```

curlでリクエストしてみます。
```
curl http://127.0.0.1:3000/hello
{"message": "hello world"}(base)
```

API Gatewayの方のlog:
```
2019-07-25 14:05:31 Invoking app.lambda_handler (python3.6)
2019-07-25 14:05:31 Found credentials in shared credentials file: ~/.aws/credentials

Fetching lambci/lambda:python3.6 Docker container image......
2019-07-25 14:05:34 Mounting /Users/outan/workspace/aws/billing/hello_world as /var/task:ro,delegated inside runtime container
START RequestId: cf58f644-552a-4308-b6cb-55c5a15ac178 Version: $LATEST
END RequestId: cf58f644-552a-4308-b6cb-55c5a15ac178
REPORT RequestId: cf58f644-552a-4308-b6cb-55c5a15ac178 Duration: 5 ms Billed Duration: 100 ms Memory Size: 128 MB Max Memory Used: 19 MB
2019-07-25 14:05:35 No Content-Type given. Defaulting to 'application/json'.
2019-07-25 14:05:35 127.0.0.1 - - [25/Jul/2019 14:05:35] "GET /hello HTTP/1.1" 200 -
```

# デプロイ
## 認証情報
デプロイ時、AWSリソースの作成・管理を行う権限を持ったIAMユーザーが必要です。

## テンプレートを検証( sam validate )
sam validate でテンプレートを検証できます。
本当にcloudformationのスタックが作成できるかどうかの検証ではなく、あくまでもSAM
テンプレートが正しくCloudformationの文法に変換できるかどうかというYAMLファイルのフォーマットを検証するだけ。

```
$ sam validate
2019-07-25 14:07:00 Found credentials in shared credentials file: ~/.aws/credentials
```

## S3バケットを作成( aws s3 mb )
AWS CLI でS3バケットを作成します。
```
$ aws s3 mb s3://sample-sam-hello-world-outan
make_bucket: sample-sam-hello-world-outan

$ aws s3 ls | ag sample-sam-hello-world-outan
2019-07-25 14:10:46 sample-sam-hello-world-outan
```

## パッケージ化してS3にアップロード( sam package )
sam packegeの代わりに、aws cloudformation packageでも実行できる。
https://dev.classmethod.jp/cloud/aws/understanding-codeuri-property-and-deployment-package-in-serverless-application-model/
```
$ sam package \
>     --output-template-file packaged-template.yaml \　　　**→生のsam templateをベースにして、 cloudformations用のtemplateへ変換**
>     --s3-bucket sample-sam-hello-world-outan
Uploading to 2cf4a877845b58e566c2fd9ceb751b40  847 / 847.0  (100.00%)
Successfully packaged artifacts and wrote output template to file packaged-template.yaml.
Execute the following command to deploy the packaged template
aws cloudformation deploy --template-file /Users/outan/workspace/aws/billing/packaged-template.yaml --stack-name <YOUR STACK NAME>
```
最後のところのcloudfarmation deployコマンドはどういう意味合い？　
次の段階で、こうやりないさい？
```
aws cloudformation deploy --template-file /Users/outan/workspace/aws/billing/packaged-template.yaml --stack-name <YOUR STACK NAME>
```

```
$ aws s3 ls s3://sample-sam-hello-world-outan
2019-07-25 14:13:50        847 2cf4a877845b58e566c2fd9ceb751b40

$ lsal packaged-template.yaml
12908350606 -rw-r--r--  1 outan  staff  -  1.0K  7 25 14:13:50 2019 packaged-template.yaml

$ aws cloudformation list-stacks　⇒なにもない。
```
S3上ではlambdaのsourcecodeのみで、 生成されていたcloudfarmationようtemplate packaged-template.yamlはローカルに生成されていた。

## デプロイ( sam deploy )
stack-nameは任意でかまいませんが、その名前でAPI GatewayのAPIやLamabda関数の接頭辞になる。
```
$ aws cloudformation deploy --template-file /Users/outan/workspace/aws/billing/packaged-template.yaml --stack-name sam-app-hello-world --capabilities CAPABILITY_IAM

Waiting for changeset to be created..
Waiting for stack create/update to complete
Successfully created/updated stack - sam-app-hello-world
```
※--capabilities CAPABILITY_IAMがないと、以下のエラーが発生する。
```
Failed to create the changeset: Waiter ChangeSetCreateComplete failed: Waiter encountered a terminal failure state Status: FAILED. Reason: Requires capabilities : [CAPABILITY_IAM]
```
※ sam deployを使わずに、 cloudfomation deployでも同じことができるのかな？

## 作成されたリソースを確認( aws cloudformation list-stack-resources )
$ aws cloudformation list-stack-resources --stack-name sam-app-hello-world
```
{
    "StackResourceSummaries": [
        {
            "LogicalResourceId": "HelloWorldFunction",
            "PhysicalResourceId": "sam-app-hello-world-HelloWorldFunction-1JI9RYXNVG0GT",
            "ResourceType": "AWS::Lambda::Function",
            "LastUpdatedTimestamp": "2019-07-25T05:22:07.676Z",
            "ResourceStatus": "CREATE_COMPLETE"
        },
        {
            "LogicalResourceId": "HelloWorldFunctionHelloWorldPermissionProd",
            "PhysicalResourceId": "sam-app-hello-world-HelloWorldFunctionHelloWorldPermissionProd-1FI4EEXTBZCKQ",
            "ResourceType": "AWS::Lambda::Permission",
            "LastUpdatedTimestamp": "2019-07-25T05:22:23.656Z",
            "ResourceStatus": "CREATE_COMPLETE"
        },
        {
            "LogicalResourceId": "HelloWorldFunctionHelloWorldPermissionTest",
            "PhysicalResourceId": "sam-app-hello-world-HelloWorldFunctionHelloWorldPermissionTest-CZ0SCCRDLC22",
            "ResourceType": "AWS::Lambda::Permission",
            "LastUpdatedTimestamp": "2019-07-25T05:22:24.217Z",
            "ResourceStatus": "CREATE_COMPLETE"
        },
        {
            "LogicalResourceId": "HelloWorldFunctionRole",
            "PhysicalResourceId": "sam-app-hello-world-HelloWorldFunctionRole-10P56J80CLZNP",
            "ResourceType": "AWS::IAM::Role",
            "LastUpdatedTimestamp": "2019-07-25T05:22:02.846Z",
            "ResourceStatus": "CREATE_COMPLETE"
        },
        {
            "LogicalResourceId": "ServerlessRestApi",
            "PhysicalResourceId": "wmxs02bswh",
            "ResourceType": "AWS::ApiGateway::RestApi",
            "LastUpdatedTimestamp": "2019-07-25T05:22:11.062Z",
            "ResourceStatus": "CREATE_COMPLETE"
        },
        {
            "LogicalResourceId": "ServerlessRestApiDeployment47fc2d5f9d",
            "PhysicalResourceId": "z8tjhe",
            "ResourceType": "AWS::ApiGateway::Deployment",
            "LastUpdatedTimestamp": "2019-07-25T05:22:14.167Z",
            "ResourceStatus": "CREATE_COMPLETE"
        },
        {
            "LogicalResourceId": "ServerlessRestApiProdStage",
            "PhysicalResourceId": "Prod",
            "ResourceType": "AWS::ApiGateway::Stage",
            "LastUpdatedTimestamp": "2019-07-25T05:22:18.339Z",
            "ResourceStatus": "CREATE_COMPLETE"
        }
    ]
}
```

## API Gatewayのエンドポイントを確認

```
$ aws cloudformation describe-stacks \
> --stack-name sam-app-hello-world \
> --query 'Stacks[].Outputs[?OutputKey==`HelloWorldApi`]' \
> --output table
--------------------------------------------------------------------------------------------
|                                      DescribeStacks                                      |
+-------------+----------------------------------------------------------------------------+
|  Description|  API Gateway endpoint URL for Prod stage for Hello World function          |
|  OutputKey  |  HelloWorldApi                                                             |
|  OutputValue|  https://wmxs02bswh.execute-api.ap-northeast-1.amazonaws.com/Prod/hello/   |
+-------------+----------------------------------------------------------------------------+
```
![image](https://user-images.githubusercontent.com/1635306/61854017-32dd5800-aef8-11e9-9363-e1282dd6c544.png)


curlでリクエストしてみます。

```
$ curl https://wmxs02bswh.execute-api.ap-northeast-1.amazonaws.com/Prod/hello/
{"message": "hello world"}(base)
```

## 削除( aws cloudformation delete-stack )
```
$ aws cloudformation delete-stack --stack-name sam-app-hello-world
⇒実行がすぐ終わり、成功したどうかがわからなにようが、しばらく以下のコマンドで確認したら、削除できた。
$ aws cloudformation list-stack-resources --stack-name sam-app-hello-world

An error occurred (ValidationError) when calling the ListStackResources operation: Stack with id sam-app-hello-world does not exist
```

S3 bucketやbucket中のものはまだ残る。
```
$ aws s3 ls | ag sample-sam-hello-world-outan
2019-07-25 14:10:46 sample-sam-hello-world-outan

$ aws s3 ls s3://sample-sam-hello-world-outan
2019-07-25 14:13:50        847 2cf4a877845b58e566c2fd9ceb751b40
```

## 更新
lambda関数やtemplate.yamlなどのファイルを更新したら、以下の手順で再実行する必要がある。(template.ymlをベースにbuildする)
buildの目的：
https://dev.classmethod.jp/cloud/aws/aws-sam-simplifies-deployment/
HelloWorldFunctionディレクトリ以下 = Built Artifacts：
hello_world 以下のpythonファイルと、そこで使われるパッケージのファイル群がダウンロードされています。
template.yaml = Built Template：
カレントディレクトリ（アプリケーションルートディレクトリ）に存在した template.yaml が変換されたものです。


```
$ sam build
2019-07-26 20:31:50 Building resource 'NotifyBillingToSlackFunction'
2019-07-26 20:31:50 Running PythonPipBuilder:ResolveDependencies
2019-07-26 20:31:52 Running PythonPipBuilder:CopySource

Build Succeeded

Built Artifacts  : .aws-sam/build
Built Template   : .aws-sam/build/template.yaml

Commands you can use next
=========================
[*] Invoke Function: sam local invoke
[*] Package: sam package --s3-bucket <yourbucket>

追記：ロケール環境に必要なpythonがinstallされていない場合は、buildが失敗する。 
sam build
Building resource 'HelloWorldFunction'

Build Failed
Error: PythonPipBuilder:Validation - Binary validation failed for python, searched for python in following locations  : ['/Users/outan/.pyenv/versions/anaconda3-2018.12/bin/python', '/Users/outan/.pyenv/shims/python', '/usr/local/bin/python', '/usr/bin/python'] which did not satisfy constraints for runtime: python3.8. Do you have python for runtime: python3.8 on your PATH?

--use-containerでbuildできる。
sam build --use-container
Starting Build inside a container
Building resource 'HelloWorldFunction'

Fetching lambci/lambda:build-python3.8 Docker container image →新しいlambci/lambda:build-python3.8のimageをダンロード
Mounting /Users/outan/workspace/aws/uriba-watch-sam/hello_world as /tmp/samcli/source:ro,delegated inside runtime container

Build Succeeded

Built Artifacts  : .aws-sam/build
Built Template   : .aws-sam/build/template.yaml

Commands you can use next
=========================
[*] Invoke Function: sam local invoke
[*] Deploy: sam deploy --guided

Running PythonPipBuilder:ResolveDependencies
Running PythonPipBuilder:CopySource

lsal .aws-sam/*
total 8
14323005 drwxr-xr-x  15 outan  staff  -  480B  2 17 13:08:31 2020 HelloWorldFunction/
14323161 -rw-r--r--   1 outan  staff  -  1.0K  2 17 13:08:32 2020 template.yaml
```


```
sam package --output-template-file packaged-template.yaml --s3-bucket lambda-source-kasumi
Uploading to cc716a10a7cd7df95d9f5fcf172a7cf0  559476 / 559476.0  (100.00%)
Successfully packaged artifacts and wrote output template to file packaged-template.yaml.
Execute the following command to deploy the packaged template
aws cloudformation deploy --template-file /Users/outan/workspace/aws/billing/packaged-template.yaml --stack-name <YOUR STACK NAME>


$ sam deploy     --template-file packaged-template.yaml --stack-name NotifyBillingToSlack --capabilities CAPABILITY_IAM --parameter-overrides SlackWebhookUrl=https://hooks.slack.com/services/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

Waiting for changeset to be created..
Waiting for stack create/update to complete
Successfully created/updated stack - NotifyBillingToSlack
```

追記：
これまで
```
$ aws s3 mb s3://(バケット名)
$ sam package --s3-bucket (バケット名) --output-template-file out.yaml
$ sam deploy --template-file out.yaml --capabilities CAPABILITY_IAM --stack-name (CFnスタック名)
```
これから
```
sam deploy
```