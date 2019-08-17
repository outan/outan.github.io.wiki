```
aws s3 rb s3://takeya-rep --force
remove_bucket failed: s3://takeya-rep An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty. You must delete all versions in the bucket.


aws s3 rm --recursive s3://takeya-rep
delete: s3://takeya-rep/takeya02/2018-02-08/2018_02_08_14_01_38_560.png
delete: s3://takeya-rep/takeya02/2018-02-08/2018_02_08_14_01_44_565.png
delete: s3://takeya-rep/takeya02/2018-02-08/2018_02_08_14_01_45_567.png
.....

aws s3 rb s3://takeya-rep --force
remove_bucket failed: s3://takeya-rep An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty. You must delete all versions in the bucket.
```
中身は全部deleteされていたが、bucketはまだ削除できないよう。 obeject versionsはまだ残っている。



```
aws s3api get-bucket-versioning --bucket takeya-rep
{
    "Status": "Enabled",
    "MFADelete": "Enabled"
}


aws s3api put-bucket-versioning --bucket takeya-rep --versioning-configuration Status=Suspended
An error occurred (AccessDenied) when calling the PutBucketVersioning operation: MfaDelete tag required in VersioningConfiguration when MfaDelete already enabled
```

https://docs.aws.amazon.com/cli/latest/reference/s3api/put-bucket-versioning.html
```
aws s3api put-bucket-versioning --bucket takeya-rep --versioning-configuration Status=Suspended,MFADelete=Disabled

An error occurred (AccessDenied) when calling the PutBucketVersioning operation: Mfa Authentication must be used for this request
```

※Mfa Authenticationを有効した操作履歴：
```
%aws s3api put-bucket-versioning \
> --bucket takeya \
> --versioning-configuration MFADelete=Enabled,Status=Enabled \
> --mfa "arn:aws:iam::451463992757:mfa/outan_iam 294840"

An error occurred (AccessDenied) when calling the PutBucketVersioning operation: This operation may only be performed by the bucket owner

%aws s3api put-bucket-versioning --bucket takeya-rep --versioning-configuration MFADelete=Enabled,Status=Enabled --mfa "arn:aws:iam::451463992757:mfa/root-account-mfa-device 960420"

%aws s3api get-bucket-versioning --bucket takeya-rep
{
    "Status": "Enabled",
    "MFADelete": "Enabled"
}
```


### Mfa Authentication無効にする
```
aws s3api put-bucket-versioning --bucket takeya-rep --versioning-configuration Status=Suspended,MFADelete=Disabled --mfa "arn:aws:iam::451463992757:mfa/outan_iam 735327"

An error occurred (AccessDenied) when calling the PutBucketVersioning operation: This operation may only be performed by the bucket owner

aws s3api put-bucket-versioning --bucket takeya-rep --versioning-configuration Status=Suspended,MFADelete=Disabled --mfa "arn:aws:iam::451463992757:mfa/root-account-mfa-device 921552" --profile root

aws s3api get-bucket-versioning --bucket takeya-rep
{
    "Status": "Suspended",
    "MFADelete": "Disabled"
}
```


削除：
versionidを指定しないと、削除できない。
```
aws s3 rb s3://takeya-rep --force
remove_bucket failed: s3://takeya-rep An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty. You must delete all versions in the bucket.

aws s3 rm --recursive s3://takeya-rep
```

https://stackoverflow.com/questions/29809105/how-do-i-delete-a-versioned-bucket-in-aws-s3-using-the-cli
方法１
```
#!/usr/bin/env python
import boto3

s3 = boto3.resource('s3')
bucket = s3.Bucket('your-bucket-name')
bucket.object_versions.all().delete()
```
Works fine also for very large amounts of object versions, although it might take some time in that case.
実行してもなにも表示せず、どれぐらい削除できたのかは進捗がわからない。
**boto3.set_stream_loggerを追加すると、ログが表示できるようになるが、うざい。**


方法２：
```
import boto

s3 = boto.connect_s3()
bucket = s3.get_bucket("your-bucket-name-here")

chunk_counter = 0 #this is simply a nice to have
keys = []
for key in bucket.list_versions():
    keys.append(key)
    if len(keys) > 1000:
        bucket.delete_keys(keys)
        chunk_counter += 1
        keys = []
        print("Another 1000 done.... {n} chunks so far".format(n=chunk_counter))

bucket.delete_keys(keys)
print("Last {k} done.... {n} chunks so far".format(k=len(keys),n=chunk_counter+1))
#bucket.delete() #as per usual uncomment if you're sure!
```
⇒for loop終わった後、bucket.delete_keys(keys)を実行しないと、最後の1000未満のobjectが削除対象にはならない。



```
python delete_object_versions2.py
Another 1000 done.... 1 chunks so far
Another 1000 done.... 2 chunks so far
Another 1000 done.... 3 chunks so far
Another 1000 done.... 4 chunks so far
Another 1000 done.... 5 chunks so far
Another 1000 done.... 6 chunks so far
...
```

### prefix指定で、一部のobject version 削除
.filter(Prefix='logs/')を追加：
```
#!/usr/bin/env python
import boto3
#boto3.set_stream_logger()

s3 = boto3.resource('s3')
bucket = s3.Bucket('takeya')
bucket.object_versions.filter(Prefix='logs/').all().delete()
```

http://boto.cloudhackers.com/en/latest/ref/s3.html
prefix='logs/'を指定
```
import boto

s3 = boto.connect_s3()
bucket = s3.get_bucket("takeya")

chunk_counter = 0 #this is simply a nice to have
keys = []
for key in bucket.list_versions(prefix='logs/'):
    keys.append(key)
    if len(keys) > 1000:
        bucket.delete_keys(keys)
        chunk_counter += 1
        keys = []
        print("Another 1000 done.... {n} chunks so far".format(n=chunk_counter))

bucket.delete_keys(keys)
print("Last {k} done.... {n} chunks so far".format(k=len(keys),n=chunk_counter+1))

#bucket.delete() #as per usual uncomment if you're sure!
```