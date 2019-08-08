
以下のように検証環境用のjobTemplateを作成して、queueをdefaultのではなく、個別に作成した新しいqueueを設定
![image](https://user-images.githubusercontent.com/1635306/62675180-d9d5ef80-b9e0-11e9-91c6-316fc6a75701.png)

上記のjobTemplateの詳細画面から[Create job]ボタンを押下して、job作成すると、queueは正しく反映されている。
![image](https://user-images.githubusercontent.com/1635306/62675198-ee19ec80-b9e0-11e9-8c15-5f339b8cbd9f.png)


### python SDKからJoBTemplateを呼び出す場合の動作
https://qiita.com/gion/items/80a63d242663ea6259de
* queueを指定しない：　なぜかdefaultのQueueが使われる
* queueを明確に他のqueueを指定する：　新しいqueueが使われる。

```
  client = boto3.client('mediaconvert', endpoint_url=MEDIACONVERT_ENDPOINT)
    result = client.create_job(
        Role         = MEDIACONVERT_ROLE,
        JobTemplate  = JOB_TEMPLATE_NAME,
        Settings     = settings, #入力ファイルの情報や、上書きしたいパラメータの情報などを渡す。Settingsは必須項目
        UserMetadata = user_metadata,# jobにユーザ定義のデータを紐付けることもできる。S3 object metadataとは
    )

def make_settings(bucket, key):
    # APIリファレンスを参考に設定(Inputs必須)
    return \
    {
        "Inputs": [
            {
                "FileInput": f"s3://{bucket}/{key}",
            }
        ]
    }
```
※"FileInput": f"s3://{bucket}/{key}"中にfという文字列はf文字列による文字列への変数展開である。    
https://www.headboost.jp/python-strings-variables/


#### Queueに関する説明
https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/mediaconvert.html#MediaConvert.Client.create_job
> Queue (string) -- Optional. When you create a job, you can specify a queue to send it to. If you don't specify, the job will go to the default queue. For more about queues, see the User Guide topic at http://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html.

#### Job templatesについて
https://docs.aws.amazon.com/mediaconvert/latest/ug/what-is.html

`Job templates
A job template specifies all the settings for a complete job, except for your IAM role and those settings that are likely to change for each job, such as the input file location and name, and user metadata that you might tag the job with. You create a job template by specifying all input settings other than input location and file name, and then specifying all the outputs that the job will generate. You can specify the settings for each output by choosing a preset for the output or by specifying each output setting individually.`

今の動作はbugなのかはよくわからないが、とりあえず、SDKでJoBTemplateを呼び出す場合は、queueも指定します。
