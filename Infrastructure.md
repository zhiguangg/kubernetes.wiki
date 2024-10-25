# create a production ready kubernetes cluster on aws
### pre-deployment
1. create an IAM user, kops, with the following aws policy attached
> 1. AmazonEC2FullAccess.
> 2. AmazonS3FullAccess.
> 3. AmazonRoute53FullAccess.
> 4. VPCFullAccess.
> 5. IAMFullAccess.
> * safely store access key id and secret access key
2. create a s3 bucket to store state of configuration.
> 1. name is k8s-course-us-east.
> 2. leave everything as default. (block public access)