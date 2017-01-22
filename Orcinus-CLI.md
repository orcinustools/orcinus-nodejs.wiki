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

Remove all service which are created using custom orcinus file (i.e., `app.yml`)
```bash
$ orcinus rm -f app.yml
delete :web1

delete :web2
```

## Scaling Service
```bash
$ orcinus scale web1=5
```

## Rolling Update
```bash
$ orcinus update -f app.yml
```

## Inspect all service
```bash
$ orcinus inspect -f app.yml
```
