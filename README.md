# Вопрос 1

```bash
awk '{total[$1]+=$10} END {for (i in total) printf "%d bytes for %s\n", total[i], i}' access.log
```
# Вопрос 2

```bash
lsof --iTCP --sTCP:ESTABLISHED
```
# Вопрос 3
Судя по графику questions примерно в 13:00 запросы к БД перестали обрабатываться. Также в это время резко увеличилось количество одновременно открытых потоков клиентов. График connections показывает что количество открытых соединений с БД достигло лимита в 3000. Превышение максимума привело к отказу БД и сбою приложения.

# Вопрос 4
Начать следует с того что версия Ubuntu:latest может привести к сбою в работе приложения из-за конфликта поддерживаемых версий. Для стабильной работы следует указывать конкретную версию: FROM ubuntu:22.04. Также инструкция MAINTAINER является устаревшей, она заменяется более вариативным LABEL. Далее по файлу COPY идет перед RUN, это означает что при любом изменении файлов будут переустанавливаться зависимости. Сначала нужно сделать установку пакетов, но для уменьшения количества слоев лучше объединить команды в одну:
```dockerfile
RUN apt-get update \
    && apt-get install -y nginx
```
Также можно добавить очистку списков пакетов:
```dockerfile
&& rm -rf /var/lib/apt/lists/*
```
COPY . копирует весь контекст включая временные файлы. Надо указывать четкие директории для копирования или создавать файл .dockerignore
При работе с nginx лучше указать рабочие порты контейнера: EXPOSE 8000
В данном файле запуск происходит от root пользователя. Для безопасности следует добавить отдельного пользователя.
Таким образом, итоговый файл может выглядеть так:

```dockerfile
FROM ubuntu:22.04

LABEL maintainer="MyCompany"

RUN apt-get update \
    && apt-get install -y nginx \
    && rm -rf /var/lib/apt/lists/*

COPY ./html /var/www/html

EXPOSE 8000

RUN useradd -m myuser
USER myuser

CMD ["nginx", "-g", "daemon off;"]
```

# Вопрос 5
В первую очередь надо убедиться в недоступности сервиса. Проверить с помощью curl или подключиться к сервисам мониторинга и посмотреть коды возврата. Далее самым быстрым решением будет перезапуск nginx. Если это не поможет, то надо проверить нагрузку на систему: посмотреть процессы с помощью htop, проверить доступность памяти. Пока проводится диагностика следует исключить узел из общей сети. Если используется балансировщик, то надо временно убрать проблемный узел из него. После этого, если проблема не решена, то надо смотреть логи nginx, проверять конфиги и сетевое соединение.

# Вопрос 6
Для запуска контейнера из образа сначала надо создать Deployment манифест где будет указано количество реплик, проверка готовности и работы приложения.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  strategy:
    type: RollingUpdate
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: my-app-image
        ports:
        - containerPort: 80
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 30
          periodSeconds: 20
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```
Данный манифест запустит 3 реплики приложения, отказоустойчивость и готовность проверяется при помощи livenessProbe и readinessProbe. В код нужно добавить путь к этим эндпоинтам приложения. Для настройки внешнего доступа надо написать Service манифест, обычно для облачного доступа используется LoadBalancer

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-loadbalancer-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```
Для масштабирования можно использовать HPA, для этого тоже нужен отдельный манифест.
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 80
  - type: Resource
    resource:
      name: memory
      target:
        type: AverageValue
        averageValue: 300Mi
```
Для развертывания надо выполнить
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f hpa.yaml
```

# Вопрос 7
Для начала я попрошу его не волноваться и скажу что проблема исправима. Потом выясню конкретные детали, что именно не работает, какие ошибки видят пользователи, когда появилась проблема. Это поможет предположить в чем может заключаться проблема. Далее я сам проверю доступность сервиса, подключусь к сервисам мониторинга и попытаюсь выяснить проблему. Если отказали только несколько узлов, то уберу их из балансировщика, чтобы перенаправить весь трафик на рабочие ноды. Далее я перезапущу сервис полностью, если не поможет, то пойду изучать логи. Сначала проверю нагрузку на систему, потом буду искать ошибки в работе приложения.
