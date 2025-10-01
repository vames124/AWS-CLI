# Create IAM user on the CLI
aws iam create-user --user-name iam-user 

# Then create a login profile for the newly created user by giving them a default password
# It is also best advised that you require the user to change their password immediately after the first log in
```bash
aws iam create-login-profile --user-name iam-user --password 'sTronGpassw0rd!'
```
# By default, the principle of least privilege is applied to all IAM accounts created on AWS, it's only after that permissions are defined for each accounts based on their purpose and user instructions
# In this case, the user is only allowed READ permissions to S3 buckets, so they can only view S3 bucket contents and cannot do anything else, not provision EC2 instances or create/delete S3 buckets. These permissions are given in the form of AWS IAM Policies. These policies are sets of predefined instructions that tells the AWS API the list of things that an IAM Account is permitted to do, majority of these permissions are already pre-baked and are readilly available on the AWS IAM Console, but custom permissions can alos be written in JSON and attached to users. Groups can also be created, and these permissions can also be attached to groups, and then any IAM user added to these groups will automatically inherit these permissions -->
```bash
aws iam attach-user-policy --user-name iam-user --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```
# S3 BUCKET CREATION AND SECURITY

# Firstly, I created the bucket with the following script
```bash
aws s3 mb s3://john-security-labs-20251001
```
# This script tells S3 to make a bucket with the name 'john-security-labs-20251001

# The next logical thing isto enable encryption by default on the bucket. This is for security of the information stored on the bucket
# the following script does just that
```bash
aws s3api put-bucket-encryption --bucket john-security-labs-20251001 --server-side-encryption-configuration '{
'Rules': [{
'ApplyServerSideEncryptionByDefault':{'SSEAlgorithm': 'AES256'}
}]
}'
```
# It's usually advised to use double quotes when writing your JSON parameters. Else the API's gonna be screaming at you lol 
# You can then check if the encryption is truly activated with the following script
```bash
aws s3api get-bucket-encryption --bucket john-security-labs-20251001
```
# Ideally the next step in securing your S3 bucket is blocking all public access, (Except if you're hosting a website with S3) You can block all public access with the floowing script
```bash
aws s3api put-public-access-block --bucket john-security-labs-20251001 --public-access-block-configuration '{            
    "BlockPublicAcls": true,
    "IgnorePublicAcls": true,
    "BlockPublicPolicy": true,
    "RestrictPublicBuckets": true
  }'
  ```
# CLOUDTRAIL LOGGING AND CLOUDWATCH SYNC WITH CLI-->
# Cloudtrail is used to log and monitor each activity done with the aws account. since ecery action on the aws account is an API call, these calls can then be recorded, monitored and analysed to see who did what and when

# In this lab, I am using my pre-deployed S3 bucket, this will not be the case in most IRL work scenarios, so I am adding a bucket policy that enables CloudTrail to log/write events to the bucket
```bash
aws s3api put-bucket-policy \
  --bucket john-security-labs-20251001 \
  --policy '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Sid": "AWSCloudTrailAclCheck",
        "Effect": "Allow",
        "Principal": { "Service": "cloudtrail.amazonaws.com" },
        "Action": "s3:GetBucketAcl",
        "Resource": "arn:aws:s3:::john-security-labs-20251001"
      },
      {
        "Sid": "AWSCloudTrailWrite",
        "Effect": "Allow",
        "Principal": { "Service": "cloudtrail.amazonaws.com" },
        "Action": "s3:PutObject",
        "Resource": "arn:aws:s3:::john-security-labs-20251001/AWSLogs/<306980977523/*",                                                                 
        "Condition": { "StringEquals": { "s3:x-amz-acl": "bucket-owner-full-control" } }
      }
    ]
  }'
```
# Then I created a trail with the bucket, gave the trail a name, and defined it as a multi-region trail
```bash
  aws cloudtrail create-trail --name SecurityTrail --s3-bucket-name john-security-labs-20251001 --is-multi-region-trail
```
#  I kicked off the logging with the following script
```bash
  aws cloudtrail start-logging --name SecurityTrail
```
#  I got the trail status with
 ```bash
  aws cloudtrail get-trail-status --name SecurityTrail
```
#  I then queried my security logs from cloudtrail with this script
```bash 
  aws cloudtrail lookup-events --max-results 10 
```   
#  This script limits the number of results to 10, by defualt the CLI gets 50 results, and if you have more, you get given a 'Next Token'

#  This is where I end my practice. Please check the screenshots folder to see some of the screenshots I took during these exercise, there you would see the importance of giving your S3 bucket a globally unique name, and making sure you're as sensitive about your naming case (uppercase or lowercase)  as Cloudtrail and other AWS services are. 
![Screenshots](./screenshots/)
# In future practice, I’ll sync CloudTrail logs with CloudWatch and expand into log monitoring, alerts, and automation. Thanks for reading!