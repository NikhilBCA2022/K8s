

<------------install metrics API------------------------->
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml



<----------------edit file--------------------->
kubectl -n kube-system edit deployment metrics-server

paste : containers:
            -args:
              - --kubelet-insecure-tls
              - --kubelet-preferred-address-types=InternalIP,Hostname,ExternalIP

              
<------------------------Restart the deployment--------------------->
kubectl -n kube-system rollout restart deployment metrics-server

<---------to create cluster level metrics dashboard----------------->
 kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.7.0/aio/deploy/recommended.yaml


<------create token------->
kubectl -n kubernetes-dashboard create token admin-user


 <-------create proxy --------------->
kubectl proxy

<------------then port forward------------>
kubectl port-forward -n kubernetes-dashboard svc/kubernetes-dashboard 8443:443