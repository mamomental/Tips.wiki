### find pod name
```
kubectl get pods | grep name=[name] | cut -d ' ' -f  1
```