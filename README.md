# Домашнее задание к занятию «Хранение в K8s. Часть 1»

## Описание заданий

https://github.com/netology-code/kuber-homeworks/blob/main/2.1/2.1.md

### Цель задания

В тестовой среде Kubernetes нужно обеспечить обмен файлами между контейнерам пода и доступ к логам ноды.

------

### Чеклист готовности к домашнему заданию

1. Установленное K8s-решение (например, MicroK8S).
2. Установленный локальный kubectl.
3. Редактор YAML-файлов с подключенным GitHub-репозиторием.

------

### Дополнительные материалы для выполнения задания

1. [Инструкция по установке MicroK8S](https://microk8s.io/docs/getting-started).
2. [Описание Volumes](https://kubernetes.io/docs/concepts/storage/volumes/).
3. [Описание Multitool](https://github.com/wbitt/Network-MultiTool).

------

### Задание 1 

**Что нужно сделать**

Создать Deployment приложения, состоящего из двух контейнеров и обменивающихся данными.

1. Создать Deployment приложения, состоящего из контейнеров busybox и multitool.
2. Сделать так, чтобы busybox писал каждые пять секунд в некий файл в общей директории.
3. Обеспечить возможность чтения файла контейнером multitool.
4. Продемонстрировать, что multitool может читать файл, который периодоически обновляется.
5. Предоставить манифесты Deployment в решении, а также скриншоты или вывод команды из п. 4.

------

### Задание 2

**Что нужно сделать**

Создать DaemonSet приложения, которое может прочитать логи ноды.

1. Создать DaemonSet приложения, состоящего из multitool.
2. Обеспечить возможность чтения файла `/var/log/syslog` кластера.
3. Продемонстрировать возможность чтения файла изнутри пода.
4. Предоставить манифесты Deployment, а также скриншоты или вывод команды из п. 2.

------

## Выполнение заданий

### Чек окружения

```
Debian 12 x86_64

minikube - https://minikube.sigs.k8s.io/docs/start/

docker - https://www.docker.com/get-started/

local kubectl - https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

# docker ready

# install minikube
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube_latest_amd64.deb
sudo dpkg -i minikube_latest_amd64.deb
minikube start
minikube status

# local kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
kubectl get nodes

```

### Решение 1

Создаём deployment-rw-containers.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rw-containers
  labels:
    app: rw-containers
spec:
  replicas: 1
  selector:
    matchLabels:
      app: rw-containers
  template:
    metadata:
      labels:
        app: rw-containers
    spec:
      volumes:
        # Общий volume – пустой каталог в памяти (emptyDir)
        - name: shared-data
          emptyDir: {}
      containers:
        - name: writer
          image: busybox:latest
          command: ["/bin/sh", "-c"]
          args:
            - |
              #!/bin/sh
              while true; do
                date +"%Y-%m-%d %H:%M:%S" >> /shared/data.txt
                echo "written by busybox" >> /shared/data.txt
                sleep 5
              done
          volumeMounts:
            - name: shared-data
              mountPath: /shared
        - name: reader
          image: wbitt/network-multitool:latest
          command: ["sh", "-c", "sleep infinity"]
          volumeMounts:
            - name: shared-data
              mountPath: /shared
```
Запускаем всё и ждём поднятия pods
```
kubectl apply -f deployment-rw-containers.yaml
kubectl get pods -w
```
Проверяем, что reader видит создаваемые writer данные
```
RWPOD=$(kubectl get pod -l app=rw-containers -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $RWPOD -c reader -- bash -c "cat /shared/data.txt"
```
![read_empty_shared_volume_ok](./screens/read_empty_shared_volume_ok.png)

Чистим всё
```
kubectl delete -f deployment-rw-containers.yaml
```

### Решение 2

В minicube, используемом для задания, syslog нет по пути /var/log, создадим замену
```
minikube ssh
touch /logs/syslog
chmod 777 /logs/syslog
echo "hello_world_1" > /logs/syslog
exit
```
Создаём daemonset-node-logs.yaml
```
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-log-reader
  labels:
    app: node-log-reader
spec:
  selector:
    matchLabels:
      app: node-log-reader
  template:
    metadata:
      labels:
        app: node-log-reader
    spec:
      volumes:
        - name: host-logs
          hostPath:
            path: /logs
      containers:
        - name: multitool
          image: wbitt/network-multitool:latest
          command: ["/bin/sh", "-c"]
          args:
            - |
              #!/bin/sh
              while true; do
                echo "===== $(date) – $(hostname) ====="
                # Выводим первые 20 строк syslog, чтобы не «заполнять» лог
                head -n 20 /host-logs/syslog || echo "<syslog недоступен>"
                echo "==============================="
                sleep 10
              done
          volumeMounts:
            - name: host-logs
              mountPath: /host-logs   # внутри контейнера
          # Чтобы увидеть вывод в `kubectl logs` – отключаем tty/stdin
          tty: false
          stdin: false
```
Запускаем всё и ждём поднятия pods
```
kubectl apply -f daemonset-node-logs.yaml
kubectl get ds node-log-reader
kubectl get pods -w
```
Проверяем, что логи кластера читаются
```
POD=$(kubectl get pod -l app=node-log-reader -o jsonpath='{.items[0].metadata.name}')
kubectl logs -f "$POD"

minikube ssh "echo "hello_world_2" >> /logs/syslog"
kubectl logs -f "$POD"
```
![working_with_cluster_shared_volume_ok](./screens/working_with_cluster_shared_volume_ok.png)

Чистим всё
```
kubectl delete -f daemonset-node-logs.yaml
minikube ssh "rm /logs/syslog"
```