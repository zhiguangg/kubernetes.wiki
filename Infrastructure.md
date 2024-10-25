# create a production ready kubernetes cluster on aws
### pre-deployment
1. create an IAM user with the following aws policy attached
> 1. AmazonEC2FullAccess.
> 2. AmazonS3FullAccess.
> 3. AmazonRoute53FullAccess.
> 4. VPCFullAccess.
> 5. IAMFullAccess.
> * safely store access key id and secret access key