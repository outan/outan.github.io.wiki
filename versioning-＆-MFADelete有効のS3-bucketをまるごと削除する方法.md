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


```
aws s3 rb s3://takeya-rep --force
remove_bucket failed: s3://takeya-rep An error occurred (BucketNotEmpty) when calling the DeleteBucket operation: The bucket you tried to delete is not empty. You must delete all versions in the bucket.

aws s3 rm --recursive s3://takeya-rep
```


