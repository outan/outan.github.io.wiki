## 1. aws s3 ls ワイルドカード
### aws s3 ls + grep +  excell
https://codeday.me/jp/qa/20190401/523350.html    
docsによれば、これは現在サポートされていません。最も単純な（もっとも効率的ではない）解決策は、grepを使用することです。


https://dev.classmethod.jp/cloud/aws/aws-cli-count-s3-filesize/

https://qiita.com/kashis_tw/items/92126733c1d37797a66b


```
aws s3 ls s3://kasumi-dev/original/  --recursive --human --sum  | grep ACCC8E9F20D8 >> ACCC8E9F20D8.txt

ls -al ACCC8E9F20D8.txt
-rw-r--r--@ 1 outan  staff    70K  8 16 10:14 ACCC8E9F20D8.txt

head ACCC8E9F20D8.txt
2019-07-08 02:05:03    4.9 MiB original/20190708/01/20190708_015757_6DEF_ACCC8E9F20D8/20190708_01/20190708_015757_4C05.mkv
2019-07-08 03:05:03  395.9 MiB original/20190708/02/20190708_020034_3FA4_ACCC8E9F20D8/20190708_02/20190708_020034_5448.mkv
2019-07-08 04:05:03  106.8 MiB original/20190708/02/20190708_020034_3FA4_ACCC8E9F20D8/20190708_03/20190708_030035_DE91.mkv
2019-07-08 05:05:03  182.5 MiB original/20190708/02/20190708_020034_3FA4_ACCC8E9F20D8/20190708_04/20190708_040035_86A2.mkv
2019-07-08 06:05:02  297.9 MiB original/20190708/02/20190708_020034_3FA4_ACCC8E9F20D8/20190708_05/20190708_050036_9D80.mkv
2019-07-08 07:05:03  395.7 MiB original/20190708/02/20190708_020034_3FA4_ACCC8E9F20D8/20190708_06/20190708_060037_AB1D.mkv
2019-07-08 08:05:03  347.3 MiB original/20190708/02/20190708_020034_3FA4_ACCC8E9F20D8/20190708_07/20190708_070037_98D5.mkv
2019-07-08 08:09:01   68.3 MiB original/20190708/07/20190708_075315_0661_ACCC8E9F20D8/20190708_07/20190708_075315_F904.mkv
2019-07-08 08:09:48   46.4 MiB original/20190708/07/20190708_075944_3407_ACCC8E9F20D8/20190708_07/20190708_075944_3CFB.mkv
2019-07-08 10:05:03    1.1 GiB original/20190708/09/20190708_090000_7DA5_ACCC8E9F20D8/20190708_09/20190708_090000_3DDE.mkv
```
object容量の単位はMBもあるし、GBもある。エクセスにコピーして、加工する必要があるので、手間がかかる。


### aws s3 ls + grep + awsk
awkでファイルサイズを合計(--human-readable指定せず、全部byteで表示して、awkで集計)
https://uncho.clarus.jp/post/2010/01/06/01/
```
aws s3 ls s3://kasumi-dev/original/  --recursive  --sum  | grep ACCC8E9F20D8 | awk '{i+=$3}END{print i/1024/1024/1024}'
955.818
```
↑合計955.818 G


## aws s3api list-objects
https://docs.aws.amazon.com/cli/latest/reference/s3api/list-objects.html

https://tech.ga-tech.co.jp/entry/2019/02/12/150000
s3api list-objects はこういうjsonを返してきます。
```
{
    "Contents": [
        {
            "Key": "my_prefix",
            "LastModified": "2019-01-07T02:42:17.000Z",
            "ETag": "\"11111111111111111111\"",
            "Size": 12744,
            "StorageClass": "STANDARD",
            "Owner": {
                "DisplayName": "aaaaaaaaaaaaaaaaaaaaaa",
                "ID": "1111111111111111111111111111"
            }
        }
   ]
}
```
aws s3 lsよりは lasteModefied、 storeageClassなども取得できる。それに対してqueryを書いて上げると絞り込みができます。

https://qiita.com/iery/items/73a4412395aeeed63757

--query 'Contents[?contains(Key, `"ACCC8E9F20D8"`)]でファイフ名で絞り込む。
```
aws s3api list-objects --bucket kasumi-dev --prefix 'original' --query 'Contents[?contains(Key, `"ACCC8E9F20D8"`)][Size]' | awk '{i+=$1}END{print i/1024/1024/1024}'
955.818
```

### サイズの最大ファイルを取得
https://tech.ga-tech.co.jp/entry/2019/02/12/150000
```
aws s3api list-objects --bucket kasumi-dev --prefix 'original' --query 'Contents[?contains(Key, `"ACCC8E9F20D8"`)][Size] | max_by(@, &Size)'


In function min_by(), invalid type for value: None, expected one of: ['number', 'string'], received: "null"
```

```
aws s3api list-objects --bucket kasumi-dev --prefix 'original' --query 'Contents[?contains(Key, `"ACCC8E9F20D8"`)] | max_by(@, &Size)'
{
    "Key": "original/20190721/09/20190721_090000_C782_ACCC8E9F20D8/20190721_10/20190721_100000_0E37.mkv",
    "LastModified": "2019-07-21T02:05:04.000Z",
    "ETag": "\"b34c7c324e160f0f8db72c5ef04b46b9-392\"",
    "Size": 3284117163,
    "StorageClass": "STANDARD",
    "Owner": {
        "DisplayName": "miraitenpo",
        "ID": "0df79f473db15ef3b484cf1a46b099d7612f032da7fed2e151d3c9c191a95954"
    }
}

aws s3api list-objects --bucket kasumi-dev --prefix 'original' --query 'Contents[?contains(Key, `"ACCC8E9F20D8"`)] | max_by(@, &Size)' | jq  '.Size'
3284117163

aws s3api list-objects --bucket kasumi-dev --prefix 'original' --query 'Contents[?contains(Key, `"ACCC8E9F20D8"`)] | max_by(@, &Size)' | jq  '.Size' | awk '{print $1/1024/1024/1024}'
3.05857

aws s3api list-objects --bucket kasumi-dev --prefix 'original' --query 'Contents[?contains(Key, `"ACCC8E9F20D8"`)] | min_by(@, &Size)' | jq  '.Size' | awk '{print $1/1024/1024}'
4.88116
```
サイズの一番大きいファイルは3.05857Gで、一番小さいファイルは4.8Mだ。

