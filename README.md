# Домашнее задание к занятию "`#«Сетевое взаимодействие в Kubernetes» - Ощепков Дмитрий`"

## Цель задания

Научиться настраивать доступ к приложениям в Kubernetes:

Внутри кластера через `Service (ClusterIP, NodePort)`.
Снаружи кластера через `Ingress`.
Это задание поможет вам освоить базовые принципы сетевого взаимодействия в `Kubernetes` — ключевого навыка для работы с кластерами. На практике `Service` и `Ingress` 
используются для доступа к приложениям, балансировки нагрузки и маршрутизации трафика. Понимание этих механизмов поможет вам упростить управление сервисами в рабочих окружениях 
и снизит риски ошибок при развёртывании.

## Задание 1: Настройка Service (ClusterIP и NodePort)

### Задача
- Развернуть приложение из двух контейнеров `(nginx и multitool)` и обеспечить доступ к ним:
- Внутри кластера через `ClusterIP`.
- Снаружи через `NodePort`.

### Шаги выполнения

1. **Создать Deployment** с двумя контейнерами:
- `nginx` (порт `80`).
- `multitool` (порт `8080`).
- Количество реплик: `3`.

2. **Создать Service типа ClusterIP**, который:
- Открывает `nginx` на порту `9001`.
- Открывает `multitool` на порту `9002`.

3. **Проверить доступность изнутри кластера**:

``` kubectl run test-pod --image=wbitt/network-multitool --rm -it -- sh
 curl <service-name>:9001 # Проверить nginx
 curl <service-name>:9002 # Проверить multitool
```

4. **Создать Service типа NodePort** для доступа к `nginx` снаружи.

5. **Проверить доступ с локального компьютера:**

 `curl <node-ip>:<node-port>`
или через браузер.

## Что сдать на проверку

Манифесты:
- `deployment-multi-container.yaml`
- `service-clusterip.yaml`
- `service-nodeport.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

## Задание 2: Настройка Ingress

### Задача

Развернуть два приложения (`frontend` и `backend`) и обеспечить доступ к ним через `Ingress` по разным путям.

### Шаги выполнения

1. **Развернуть два Deployment:**
- `frontend` (образ `nginx`).
- `backend` (образ `wbitt/network-multitool`).

2. **Создать Service** для каждого приложения.
3. **Включить Ingress-контроллер:**
 
`microk8s enable ingress`

4. **Создать Ingress**, который:

- Открывает `frontend` по пути `/`.
- Открывает `backend` по пути `/api`.

5. **Проверить доступность:**

 ```curl <host>/
 curl <host>/api
```

или через браузер.

## Что сдать на проверку

Манифесты:
- `deployment-frontend.yaml`
- `deployment-backend.yaml`
- `service-frontend.yaml`
- `service-backend.yaml`
- `ingress.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

# Шаблоны манифестов с учебными комментариями
## 1. Deployment (nginx + multitool)
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: # ПРИМЕР: "multi-container-app"
spec:
  replicas: # ЗАДАНИЕ: Укажите количество реплик
  selector:
    matchLabels:
      app: # ДОПОЛНИТЕ: Метка для селектора
  template:
    metadata:
      labels:
        app: # ПОВТОРИТЕ метку из selector.matchLabels
    spec:
      containers:
 - name: # ЗАДАНИЕ: Название первого контейнера
        image: nginx
        ports:
 - containerPort: 80
 - name: multitool
        image: wbitt/network-multitool
        ports:
 - containerPort: 8080
        env:
 - name: HTTP_PORT
          value: "8080" # КЛЮЧЕВОЙ МОМЕНТ: Порт должен совпадать с containerPort
```

## 2. Ingress (для frontend и backend)
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: # ЗАДАНИЕ: Придумайте имя, допустим example-ingress
  annotations:  # ВАЖНО: Эта аннотация нужна для rewrite правил
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
 - http:
      paths:
 - path: /
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя frontend Service
            port:
              number: 80
 - path: /api # КЛЮЧЕВОЙ ПУТЬ: API endpoint
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя backend Service
            port:
              number: 80
```

Ответ:
Задание 1.
Скриншот выполнения команды `kubectl get pods` и локальному подключению к `Pod` с помощью `kubectl port-forward`.
![kubectl_hello.jpg](https://github.com/OshchepkovDP/K8S-Basic-Objects/blob/main/img/kubectl_hello.jpg)
Ссылка на манифест `hello-world-pod.yaml` для создания `Pod` с именем `hello-world` и  развёртывания контейнера `gcr.io/kubernetes-e2e-test-images/echoserver:2.2`
[hello-world-pod.yaml](https://github.com/OshchepkovDP/K8S-Basic-Objects/blob/main/hello-world-pod.yaml)

Задание 2.
Скриншот выполнения команды `kubectl get pods` и локальному подключению к `Pod` с помощью `kubectl port-forward`
![kubectl_netology_web.jpg](https://github.com/OshchepkovDP/K8S-Basic-Objects/blob/main/img/kubectl_netology_web.jpg)
Ссылка на манифест `netology-web` для создания`Pod` с именем `netology-web` и развёртывания контейнера `image — gcr.io/kubernetes-e2e-test-images/echoserver:2.2`
[netology-web-pod.yaml](https://github.com/OshchepkovDP/K8S-Basic-Objects/blob/main/netology-web-pod.yaml)
Ссылка на манифест для создания `Service` с именем `netology-svc`
[netology-service.yaml](https://github.com/OshchepkovDP/K8S-Basic-Objects/blob/main/netology-service.yaml)
