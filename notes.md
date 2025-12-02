29/11/2025

rollout pode ser usado em Deployments, StatefulSets e DaemonSets.

kubectl rollout history deployment nginx-deployment

kubectl rollout history deployment nginx-deployment --revision=1

Fazer rollback para revisao 1
kubectl rollout undo deployment nginx-deployment --to-revision=1

Pausa alterações no deployment
kubectl rollout pause nginx-deployment

descongela deployment
kubectl rollout resume nginx-deployment

reinicia deployment
kubectl rollout restart nginx-deployment

desfaz ultima alteração
kubectl rollout undo nginx-deployment


