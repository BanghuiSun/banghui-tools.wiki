# 在线Markdown工具
## root@banghui:~/docker/hackmdio# cat docker-compose.yaml 
```
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    container_name: hackmd-mysql
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: hackmd
      MYSQL_USER: hackmd
      MYSQL_PASSWORD: hackmdpassword
    volumes:
      - ./mysql_data:/var/lib/mysql
    networks:
      - hackmd-network

  hackmd:
    image: hackmdio/hackmd:latest
    container_name: hackmd
    ports:
      - "3001:3000"
    environment:
      CMD_DB_URL: mysql://hackmd:hackmdpassword@mysql:3306/hackmd
      CMD_USESSL: "false"              # 如果需要 HTTPS，可设置为 true 并配置 SSL。
        #CMD_EMAIL: "591147893@qq.com.com"   # 设置管理员邮箱
        #CMD_PASSWORD: "123456"              # 设置管理员密码
      CMD_ALLOW_ORIGIN: "*"            # 可以修改为允许的跨域源
      CMD_ALLOW_ANONYMOUS: "false"     # 禁止匿名访问
      CMD_ALLOW_REGISTRATION: "false"  # 启用用户注册
    depends_on:
      - mysql
    networks:
      - hackmd-network

volumes:
  mysql_data:

networks:
  hackmd-network:
    driver: bridge
```