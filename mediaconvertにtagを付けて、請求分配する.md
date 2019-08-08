### 請求分配用tag
job Templateだけtagをつけてもbillingには反映されないようです。

https://docs.aws.amazon.com/ja_jp/mediaconvert/latest/ug/setting-up-resources-for-catt.html    
job単位で「Billing tag source (課金タグソース)」を指定する必要がある。

```
    result = client.create_job(
        BillingTagsSource='JOB_TEMPLATE',
        Role         = MEDIACONVERT_ROLE,
        JobTemplate  = JOB_TEMPLATE_NAME,
        Queue        = QUEUE,
        Settings     = settings, #入力ファイルの情報や、上書きしたいパラメータの情報などを渡す。Settingsは必須項目
        UserMetadata = user_metadata,# jobにユーザ定義のデータを紐付けることもできる。S3 object metadataとは
    )
```


### MediaConvert キュー、ジョブテンプレート、および出力プリセットのタグ付け
https://docs.aws.amazon.com/ja_jp/mediaconvert/latest/ug/tagging-queues-templates-presets.html

AWS リソースの識別や整理に役立つで、billing請求配分では使えないようです。

