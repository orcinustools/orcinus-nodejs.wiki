## Create Services
Create services using default orcinus file `orcinus.yml`.
```bash
$ orcinus create
Service web2 created
2cct8xzckyfwkmhlfprxy8tj3

Service web1 created
50a7ftc5f1jjvsz09h1bwt487
```

Create services using custom orcinus file (i.e., `app.yml`)
```bash
$ orcinus create -f app.yml
Service web2 created
2cct8xzckyfwkmhlfprxy8tj3

Service web1 created
50a7ftc5f1jjvsz09h1bwt487
```

## List all Services
```bash
$ orcinus ls -f app.yml
2cct8xzckyfw  web2  0/1       nginx  

50a7ftc5f1jj  web1  3/3       aksaramaya/docker-http-server
```

## List Process
```bash
$ orcinus ps -f app.yml
```

## Remove Services

Remove all services which are created using default orcinus file `orcinus.yml`
```bash
$ orcinus rm
delete :web1

delete :web2
```

Remove all services which are created using custom orcinus file (i.e., `app.yml`)
```bash
$ orcinus rm -f app.yml
delete :web1

delete :web2
```

## Scaling Service

Scaling service using `scale` command enables you to scale replicated service either
up or down to the desired number of replicas. To stop replicas of a service
while keeping the service active in the swarm, you can scale to 0.

command:
```bash
$ orcinus scale [service_name=num_scale]
```
Example: Scaling  `webapp` service to 5 replicas.

```bash
$ orcinus scale webapp=5
webapp scaled to 5
```

## Rolling Update

```bash
$ orcinus update -f app.yml
```

## Inspect all service
```bash
$ orcinus inspect -f app.yml
```
