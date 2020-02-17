# 今まで
### 初回：
* $ sam init
* $ sam build
* $ aws s3 mb s3://(バケット名)
* $ sam package --s3-bucket (バケット名) --output-template-file out.yaml
* $ sam deploy --template-file out.yaml --capabilities CAPABILITY_IAM --stack-name (CFnスタック名)

### その以降修正後：
* $ sam build
* $ sam package --s3-bucket (バケット名) --output-template-file out.yaml
* $ sam deploy --template-file out.yaml --capabilities CAPABILITY_IAM --stack-name (CFnスタック名)

# これから：
### 初回：
* $ sam init
* $ sam build
* ~~$ aws s3 mb s3://(バケット名)~~
* ~~$ sam package --s3-bucket (バケット名) --output-template-file out.yaml~~
* ~~$ sam deploy --template-file out.yaml --capabilities CAPABILITY_IAM --stack-name (CFnスタック名)~~
* $ sam deploy --guided

### その以降修正後：
* $ sam build
* ~~$ sam package --s3-bucket (バケット名) --output-template-file out.yaml~~
* ~~$ sam deploy --template-file out.yaml --capabilities CAPABILITY_IAM --stack-name (CFnスタック名)~~
* $ sam deploy