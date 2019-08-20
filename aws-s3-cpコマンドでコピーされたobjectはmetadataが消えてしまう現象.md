### 現象再現
```
$ aws s3api head-object --bucket entrance-nexway --key 20190808_090000_9958.mkv
{
    "AcceptRanges": "bytes",
    "LastModified": "Tue, 20 Aug 2019 08:11:02 GMT",
    "ContentLength": 644368650,
    "ETag": "\"86dad230af55a13de5954abbf4663c1c-39\"",
    "ContentType": "video/x-matroska",
    "ServerSideEncryption": "AES256",
    "Metadata": {
        "shop_id": "3",
        "camera": "axis-ACCC8E9F2049",
        "department_id": "3"
    }
}

$ aws s3 cp s3://entrance-nexway/20190808_090000_9958.mkv  s3://entrance-nexway/20190808_090000_9958-cptest.mkv
copy: s3://entrance-nexway/20190808_090000_9958.mkv to s3://entrance-nexway/20190808_090000_9958-cptest.mkv

$ aws s3api head-object --bucket entrance-nexway --key 20190808_090000_9958.mkv
{
    "AcceptRanges": "bytes",
    "LastModified": "Tue, 20 Aug 2019 08:11:02 GMT",
    "ContentLength": 644368650,
    "ETag": "\"86dad230af55a13de5954abbf4663c1c-39\"",
    "ContentType": "video/x-matroska",
    "ServerSideEncryption": "AES256",
    "Metadata": {
        "shop_id": "3",
        "camera": "axis-ACCC8E9F2049",
        "department_id": "3"
    }
}

$ aws s3api head-object --bucket entrance-nexway --key 20190808_090000_9958-cptest.mkv
{
    "AcceptRanges": "bytes",
    "LastModified": "Tue, 20 Aug 2019 10:38:54 GMT",
    "ContentLength": 644368650,
    "ETag": "\"0dea85163ff9457fd8d1d9a3f62e2930-77\"",
    "ContentType": "video/x-matroska",
    "ServerSideEncryption": "AES256",
    "Metadata": {}
}

```
元のobjectにあるMetadataがコピー先のobjectにはなくなった。


### 原因：
```
--metadata-directive (string) Specifies whether the metadata is copied from the source object or replaced with metadata provided when copying S3 objects. 
Valid values are COPY and REPLACE. If this parameter is not specified, COPY will be used by default. If REPLACE is used, the copied object will only have the metadata values that were specified by the CLI command. Note that if you are using any of the following parameters: --content-type, content-language, --content-encoding, --content-disposition, --cache-control, or --expires, you will need to specify --metadata-directive REPLACE for non-multipart copies if you want the copied objects to have the specified metadata values.

```
```
Note that if the object is copied over in parts, the source object's metadata will not be copied over, no matter the value for --metadata-directive, and instead the desired metadata values must be specified as parameters on the command line. 
```
元のファイルは600M程度なので、 copyする時にはmulti partsとしてコピーされるため、metadataが消えてしまう。