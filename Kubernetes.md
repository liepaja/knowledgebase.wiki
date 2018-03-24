## Kubernetes dashboard

`kubectl create sa my-dashboard-sa`

`kubectl create clusterrolebinding my-dashboard-sa --clusterrole=cluster-admin --serviceaccount=default:my-dashboard-sa`

`kubectl get secrets`

`kubectl describe secret my-dashboard-sa-token-`