# bdz-prsp-istio

1. Поднять миникуб
```
minikube delete --all --purge 

minikube start --driver=docker
minikube addons enable ingress
```

2. Поднять БД в Docker бд
```
docker-compose up -d
```

3. Установить istio, включить sidecar-прокси
```
curl -L https://istio.io/downloadIstio | sh -
cd istio-1.*
export PATH=$PWD/bin:$PATH

istioctl install --set profile=demo -y
kubectl label namespace default istio-injection=enabled --overwrite
kubectl rollout restart deployment -n default
```

4. Kiali (поднятие всего, что необходимо)
```
cd istio-1.*

# Prometheus
kubectl apply -f samples/addons/prometheus.yaml

# Grafana
kubectl apply -f samples/addons/grafana.yaml

# Jaeger
kubectl apply -f samples/addons/jaeger.yaml

# Kiali
kubectl apply -f samples/addons/kiali.yaml
```

5. Поднять все с помощью Helmfile в неймспейсе muffin
```
helmfile apply
```

6. Поднять туннель
```shell
minikube addons enable ingress
sudo minikube tunnel
```

7. Просмотр дашбордов
```
istioctl dashboard kiali

istioctl dashboard grafana

istioctl d jaeger
```

8. Включение трейсинга
Изменить конфигурацию kiali.yaml (см. документацию https://kiali.io/docs/configuration/p8s-jaeger-grafana/tracing/jaeger/)
В разделе `traicing` добавить:
```yaml
enabled: true
internal_url: "http://tracing.istio-system:16685/jaeger"
use_grpc: true
# Public facing URL of Jaeger
external_url: "http://jaeger.muffin-wallet.com"
```

далее применить `tracing.yaml`
```
cd istio-1.*

kubectl apply -f tracing/tracing.yaml
```

и сделать rollout для применения:
```
kubectl apply -f samples/addons/kiali.yaml
kubectl rollout restart deploy kiali -n istio-system
```

