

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