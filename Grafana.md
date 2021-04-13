### Install Grafana helmchart
Save [values.yaml](https://github.com/rss-sre-1/rss-cart-service/blob/dev/grafana/grafana-values.yaml) file in current directory and run these commands
```
helm repo add grafana https://grafana.github.io/helm-charts
help repo update
helm install grafana grafana/grafana -f values.yaml
```

### Create Grafana Ingress on Kubernetes
Save [grafana-ingress.yml](https://github.com/rss-sre-1/rss-cart-service/blob/dev/grafana/grafana-ingress.yml) file in current directory and run command
```
kubectl apply -f grafana-ingress.yml
```
