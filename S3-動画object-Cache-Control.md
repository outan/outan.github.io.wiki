https://qiita.com/KeitaMoromizato/items/b3fef6a2c9bc87662740

```
某WebメディアをGoogleのPageSpeed Insightsにて解析したところ、「画像にCache-Controlが設定されてないぞ」と怒られました。メディア内の記事には大量の画像が使われていて、それらの画像はS3にアップロードされたものを直接参照しています。
CloudFront使えよと言われて片付けられそうな案件ですが、リリース時からそんな準備万端で始められるような事業ばかりでもないわけです。既存のシステムをCloudFrontで置き換えようと思うと、もちろん画像のURLも変更されます。それに伴いシステムにも改修は入りますし、記事内に埋め込まれた画像のURLを頑張って置換する必要があります。ちょっとそれ時間かかる、ということで暫定的にS3に置いたコンテンツにCache-Controlを付けてみました。

```

```
]$ aws s3api head-object --bucket entrance-nexway --key original/20190816_100054_DA04-03.mkv
{
    "AcceptRanges": "bytes",
    "LastModified": "Fri, 16 Aug 2019 03:47:46 GMT",
    "ContentLength": 2925443,
    "ETag": "\"9a20210b34b65e970e91145e3de3fe6e\"",
    "ContentType": "video/x-matroska",
    "ServerSideEncryption": "AES256",
    "Metadata": {
        "shop_id": "3",
        "camera": "axis-ACCC8EC53DF7",
        "department_id": "4"
    }
}
```

Chromeで該当の動画(Cache-Controlづいていない)を再生、ダンロードしたら、Cache-Controlづいていないにもかかわらず、
Chromeにキャッシュされているようです。
![image](https://user-images.githubusercontent.com/1635306/63400462-dbef7380-c40e-11e9-9f54-70d8aec65c6b.png)

### キャッシュ場所：
macbookに実際にキャッシュしている場所を調査したが、  
http://www-creators.com/archives/504  
以下の箇所には存在していないようです。 (Shift + Cmd + deleteでキャッシュをクリアしたとしても、以下の二箇所に影響していないから)
```
~/Library/Application Support/Google/Chrome/Default/Application Cache/
~/Library/Application Support/com.google.Chrome/
```

### 不明なところ：
* Cache-Control metadataはブラウザのキャッシュ動作に本当に影響するかどうか。
* 動画のキャッシュタイミング(一つの動画完全にダンロードしてから、キャッシュし始めるのか？　一つの動画をダンロードするにはChromeのほうで複数のthreadで並列ダンロードする時もある)
* 大きなサイズの動画(100M以上)、再生途中で、諦めた場合は、その一部はキャッシュされるのでしょうか。(試したところで、Cache-Controlを付けても、途中で諦めた場合は、Shift + Cmd + deleteコンソール上ではキャッシュサイズが増えるが、Chromeのキャッシュサイズ制限を超えるぐらいの動画ファイルはどうなる？)


