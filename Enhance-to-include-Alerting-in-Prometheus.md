### Use eksctl to set cluster context
Sometimes, kubectl command is unable to set the context to point to EKS cluster. In such cases, use eksctl, as \
`eksctl utils write-kubeconfig --cluster=test-observability-cluster --region=us-east-1`

### Install prometheus stack
`helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace`

### Accessing the Grafana and Prometheus UI via browser
Since this is EKS, the services created under `monitoring` namespace will need to be exposed as LoadBalancer service. Hence edit the following services to change to Loadbalancer
```
k edit svc prometheus-kube-prometheus-prometheus -n monitoring
k edit svc -n monitoring  prometheus-grafana
```

Once done, the services will change as 
```
prometheus-grafana                        LoadBalancer   10.100.227.207   a7a1445359f5b4ca6918c1090cec2306-347969886.us-east-1.elb.amazonaws.com   80:32279/TCP 
prometheus-kube-prometheus-prometheus     LoadBalancer   10.100.43.79     a8af31d1db6764474b1aee134b9eab78-800413356.us-east-1.elb.amazonaws.com   9090:32580/TCP,8080:31591/TCP
```

After a while use following URL to access Grafana visualization tool in browser: \
`http://a7a1445359f5b4ca6918c1090cec2306-347969886.us-east-1.elb.amazonaws.com/`

And the following URL to access Prometheus UI in browser: \
`http://a8af31d1db6764474b1aee134b9eab78-800413356.us-east-1.elb.amazonaws.com:9090`