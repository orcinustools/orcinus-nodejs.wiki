## Create Services
Create services using default orcinus compose file `orcinus.yml`.
```bash
$ orcinus create
Service web2 created
2cct8xzckyfwkmhlfprxy8tj3

Service web1 created
50a7ftc5f1jjvsz09h1bwt487
```

Create services using custom orcinus compose file (i.e., `app.yml`)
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
```bash
$ orcinus rm -f app.yml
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
