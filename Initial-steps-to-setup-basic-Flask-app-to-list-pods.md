Welcome to the flask-cluster-ops wiki!

### Steps to build and test
Testing this code on minikube is tricky, hence used EKS

1. Install eksctl and configure `aws configure`
2. Then run the following to create cluster from CLI
> `eksctl create cluster --name test-observability-cluster --region us-east-1`
3. Once done, confirm if the context is correct set as show below
> `k config current-context`
4. Now build docker image
> `docker build -t springleo/flask-clusterconfig-reader:latest .`
5. Push the built docker image to docker.io so that it becomes available to deployment created on EKS cluster
> `docker push springleo/flask-clusterconfig-reader:latest`
6. Now, it is important to create and bind the service account and role|rolebinding so that the pods created on EKS are able to read cluster configuration
> `kubectl apply -f role.yaml`
7. Once done, create deployment 
> `kubectl apply -f deploy.yaml`
8. Expose the deployment on port 5000 - to create a new service
> `kubectl expose deployment read-cluster-deploy --name=read-cluster-svc --port=5000`
9. At this stage, both service and a corresponding endpoint should have been created. confirm it
> `kubectl get svc,ep`
10. To test this svc endpoint, create a temporary ephemeral pod with alpine/curl image through which api endpoint can be accessed
> `k run t-$RANDOM --image=alpine/curl --rm -it -- sh`
11. Once prompt is shown inside the container, hit the API endpoint
> `curl 192.168.50.132:5000/pods`

12. The output should be similar to what is shown below:
> {"pods":[{"name":"read-cluster-deploy-595cb4b6db-xrg5h","namespace":"default","status":"Running"},{"name":"t-16992-8597cd9f6d-6pqdg","namespace":"default","status":"Running"},{"name":"aws-node-dh8h8","namespace":"kube-system","status":"Running"},{"name":"aws-node-wcc6d","namespace":"kube-system","status":"Running"},{"name":"coredns-586b798467-d2qtz","namespace":"kube-system","status":"Running"},{"name":"coredns-586b798467-mxj5q","namespace":"kube-system","status":"Running"},{"name":"kube-proxy-7x4pz","namespace":"kube-system","status":"Running"},{"name":"kube-proxy-9ftr9","namespace":"kube-system","status":"Running"}]}

## NOTE
sometimes kubectl command is unable to set the context for AWS EKS on minikube, use eksctl in such cases, as
> `eksctl utils write-kubeconfig --cluster=test-observability-cluster --region=us-east-1`
