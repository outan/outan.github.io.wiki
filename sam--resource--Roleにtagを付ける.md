
以下で roleにtagをつけようとすると、エラーが発生
```
Resources:
  NotifyBillingToSlackIamRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: "sts:AssumeRole"
      Policies:
        - PolicyName: "NotifyBillingToSlackLambdaPolicy"
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action:
                  - "logs:CreateLogGroup"
                  - "logs:CreateLogStream"
                  - "logs:PutLogEvents"
                  - "ce:GetCostAndUsage"
                Resource: "*"
      Tags:
        project: kasumi

```

```
{
            "StackId": "arn:aws:cloudformation:ap-northeast-1:451463992757:stack/kasumi/23590870-b4f7-11e9-8244-06219e647854",
            "EventId": "NotifyBillingToSlackIamRole-UPDATE_FAILED-2019-08-02T11:14:52.833Z",
            "StackName": "kasumi",
            "LogicalResourceId": "NotifyBillingToSlackIamRole",
            "PhysicalResourceId": "kasumi-NotifyBillingToSlackIamRole-AYA8UERBF1VJ",
            "ResourceType": "AWS::IAM::Role",
            "Timestamp": "2019-08-02T11:14:52.833Z",
            "ResourceStatus": "UPDATE_FAILED",
            "ResourceStatusReason": "Value of property Tags must be of type List",
            "ResourceProperties": "{\"Policies\":[{\"PolicyName\":\"NotifyBillingToSlackLambdaPolicy\",\"PolicyDocument\":{\"Version\":\"2012-10-17\",\"Statement\":[{\"Action\":[\"logs:CreateLogGroup\",\"logs:CreateLogStream\",\"logs:PutLogEvents\",\"ce:GetCostAndUsage\"],\"Resource\":\"*\",\"Effect\":\"Allow\"}]}}],\"AssumeRolePolicyDocument\":{\"Version\":\"2012-10-17\",\"Statement\":[{\"Action\":\"sts:AssumeRole\",\"Effect\":\"Allow\",\"Principal\":{\"Service\":\"lambda.amazonaws.com\"}}]}}"
        }
```

### 解決方法：
https://forums.aws.amazon.com/thread.jspa?threadID=211781

```
  "Tags": [
        {
          "Key": "project",
          "Value": "kasumi"
        }
      ]
```