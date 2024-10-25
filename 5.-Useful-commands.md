### 1. Getting into a container
`minikube start`

`kubectl create -f deployment.yaml`

`bash-3.2$ kubectl get pods`
```
NAME                             READY   STATUS    RESTARTS   AGE
my-deployment-794bd7d84b-9j7wq   1/1     Running   0          2m19s
my-deployment-794bd7d84b-npk47   1/1     Running   0          2m19s
```

`kubectl exec -it my-deployment-794bd7d84b-9j7wq -- /bin/bash`
```
root@my-deployment-794bd7d84b-9j7wq:/# pwd
/
root@my-deployment-794bd7d84b-9j7wq:/# ls
bin   dev                  docker-entrypoint.sh  home  lib64  mnt  proc  run   srv  tmp  var
boot  docker-entrypoint.d  etc                   lib   media  opt  root  sbin  sys  usr
```
### 2. Getting logs
`kubectl logs my-deployment-794bd7d84b-9j7wq`
```
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
/docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
10-listen-on-ipv6-by-default.sh: info: Getting the checksum of /etc/nginx/conf.d/default.conf
10-listen-on-ipv6-by-default.sh: info: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
/docker-entrypoint.sh: Sourcing /docker-entrypoint.d/15-local-resolvers.envsh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/20-envsubst-on-templates.sh
/docker-entrypoint.sh: Launching /docker-entrypoint.d/30-tune-worker-processes.sh
/docker-entrypoint.sh: Configuration complete; ready for start up
2024/10/23 02:26:49 [notice] 1#1: using the "epoll" event method
2024/10/23 02:26:49 [notice] 1#1: nginx/1.27.2
2024/10/23 02:26:49 [notice] 1#1: built by gcc 12.2.0 (Debian 12.2.0-14) 
2024/10/23 02:26:49 [notice] 1#1: OS: Linux 5.10.57
2024/10/23 02:26:49 [notice] 1#1: getrlimit(RLIMIT_NOFILE): 1048576:1048576
2024/10/23 02:26:49 [notice] 1#1: start worker processes
2024/10/23 02:26:49 [notice] 1#1: start worker process 30
2024/10/23 02:26:49 [notice] 1#1: start worker process 31
```
### 3. Getting more information
`kubectl describe pod my-deployment-794bd7d84b-9j7wq`
### 4. Tricks for creating yaml file
`kubectl get service kubernetes -o yaml > mysrvc.yaml`
### 5. Making changes on the fly
kubernetes objects: pod, service, deployment, ingress

`kubectl edit deploy my-deployment`
### 6. See CPU and memory usage
`minikube addons enable metrics-server`

`kubectl top pod`

`kubectl top pod my-deployment-794bd7d84b-9j7wq`
```
NAME                             CPU(cores)   MEMORY(bytes)   
my-deployment-794bd7d84b-9j7wq   0m           15Mi 
```
`kubectl top node`
```
NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
minikube   864m         43%    1622Mi          76% 
```
### 7. Accessing dashboard
`minikube dashboard`