### KUBERNETES

#### Commands 
minikube start --nodes=2 - створюємо локальний кластер
touch first_pod.yaml - створюємо yaml file (додаємо опис)
kubectl apply -f first_pod.yaml - створюємо поду 
kubectl pods
kubectl get pod - перевіряємо поди
pode get ns - перевіряємо неймспейси (можемо перемикатися)
kubectl get nodes - перевірка статусу код
kubectl delete pod/nginx

kubectl apply -f rs.yaml - створюємо ReplicaSet 
ReplicaSet - a controller that ensures a specified number of identical pod replicas are running in a cluster at all times

kubectl apply -f deploy.yaml - створюємо Deploy 

![alt text](assets/terminal.png)

k9s — термінальний UI для Kubernetes
![alt text](assets/deploy-k9s.png)

namespace
![alt text](assets/namespace.png)

Можемо змінити версію та перезапустити - наші поди оновляться:
![alt text](assets/deploy-update.png)

