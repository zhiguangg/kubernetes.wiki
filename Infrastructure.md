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
> 1. name is k8s-course-us-east2.
> 2. leave everything as default. (block public access).
> 3. enable versioning.
3. setup aws cli, run below command and enter access key id and secrete access key
> `aws config`
### deploy infrastructure (kubenetes cluster) with kops
```
Link to the KOPS Documentation: https://github.com/kubernetes/kops/tree/master/docs#quick-start

How to install KOPS: https://github.com/kubernetes/kops/blob/master/docs/install.md

Creating a cluster with KOPS (note, ignore "Configure DNS"): https://github.com/kubernetes/kops/blob/master/docs/getting_started/aws.md
```
1. create env variables in aws cli
> `export KOPS_CLUSTER_NAME=kubecourse.k8s.local`

> `export KOPS_STATE_STORE=s3://k8s-course-us-east2`
2. create cluster with kops
```kops create cluster \
      --node-count=3 \
      --node-size=t2.micro \
      --master-size=t2.micro \
      --zones=us-east-2a,us-east-2b,us-east-2c
```
3. check cluster configure with
`kops edit ig --name=kubecourse.k8s.local master.us-east-2a`
4. finalize cluster

`kops update cluster --name kubecourse.k8s.local --yes`
### kubernetes contexts
1. `kubectl config user-context kubecourse.k8s.local`
### deploy pods to cluster
`kubectl create -f deployment.yaml`
### maintenance mode 
to get node ready for dev/dev op work
`kubectl drain ip-172-20-102-252.us-east-2.compute.internal`

get node ready for deploy again
`kubectl uncordon ip-172-20-102-252.us-east-2.compute.internal`
### pod affinity
label a node. (key-value pair)

`kubectl label ip-172-20-102-252.us-east-2.compute.internal location=frontend`

in affinity.yaml file, can use nodeName - just one node; nodeSelector - several node with the label
```
  containers:
  nodeSelector:
    location: frontend
```
`kubectl create -f affinity.yaml`
### taints and tolerations
`kubectl taint nodes ip-172-20-102-251.us-east-2.compute.internal team=devops:NoSchedule`

in tolerations.yaml file, 
```
  containers:
  tolerations:
    - key: "team"
      operator: "Equal"
      value: "devops"
      effect: "NoSchedule"
```
deploy
untaint
`kubectl taint nodes ip-172-20-102-251.us-east-2.compute.internal team:NoSchedule-`
### increate and recreates nodes
`kops get ig`   ig - instance group

`kops edit ig nodes`
change maxSize/minSize
`kops update cluster --yes`
### tear down infrastructure
`kops delete cluster --yes`
### alternatives 
1. aws eks - [eksctl](https://eksctl.io)
2. aws eks on aws fargate 


  




   
