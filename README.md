# Envoy forward Proxy
this is sample implementation of envoy forward proxy

### Usage
```
docker-compose up -d
```

try call via proxy
```
export http_proxy=http://172.19.0.10:10000
export https_proxy=http://172.19.0.10:10000
```

curl via proxy
```
curl https://google.com -v
curl http://google.com -v 

curl https://gopay.co.id -v
curl http://gopay.co.id -v 
```