## Copying data from S3 to EBS
​
1) Install awscli:
```
    sudo apt-get install awscli
```
2) Obtain AWS S3 credentials for the user account. This should be `<username>.csv` and looks like:

```
User Name	Password	Direct Signin Link
<username>	<password>	https://<redacted>.signin.aws.amazon.com/console
```
​

3) Run `aws configure` and enter above credentials. For region, use 'us-east-1’.

​
4) Check that you have access to s3 bucket:
```​
    ubuntu@ip-172-30-3-53:~$ aws s3 ls
    2015-05-13 00:37:05 dependence-data
    2015-05-30 17:05:25 fix-recoli-data
    2015-06-08 07:36:52 flu-antibody-data
    2015-05-20 18:47:07 hiv-antibody-data
    2016-02-09 23:17:00 mgnstorage
    2014-04-29 18:31:01 weitzman_yeast_data
```
5) Copy entire directory. I recommend using `sync` rather than `cp`. Note this part tends to hang sometimes, so just ctrl+c and run it again. By `sync`, the process will resume.

```​
     aws s3 sync s3://fix-recoli-data fix-recoli-data/
```
​
## To copy data from EBS to S3:
​
1) Create bucket using the online console https://console.aws.amazon.com/s3/home?region=us-east-1, e.g. ‘recoli-c321-data’  (use region us-east-1 for all of our stuff)
​
2) Copy data from EBS to S3
​
```
     aws s3 cp --recursive recoli s3://recoli-c321-data
```