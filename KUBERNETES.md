### restart pod
```
kubectl get pods | grep name=[name] | cut -d ' ' -f  1 | xargs kubectl delete pod {}
```