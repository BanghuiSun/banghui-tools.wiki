# 离线的 pypi docker 部署
```
# root@banghui:~/docker/pypi# cat docker-compose.yml 
services:
  pypi:
    image: pypiserver/pypiserver
    container_name: pypi
    restart: always
    volumes:
      - ./packages:/data/packages
      - /etc/localtime:/etc/localtime
    ports:
      - 80:8080
    logging:
      driver: "json-file"
      options:
        max-size: "100m"
        max-file: "3"

```