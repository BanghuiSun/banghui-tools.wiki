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
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "127.0.0.1", "-u", "root", "-prootpassword"]
      interval: 10s
      timeout: 5s
      retries: 3
    restart: always

  hackmd:
    image: hackmdio/hackmd:latest
    container_name: hackmd
    ports:
      - "3001:3000"  # 可以根据需求修改端口映射
    environment:
      CMD_DB_URL: mysql://hackmd:hackmdpassword@mysql:3306/hackmd
      CMD_USESSL: "false"  # 如果需要 HTTPS，可设置为 true 并配置 SSL
      #CMD_EMAIL: "591147893@qq.com"  # 设置管理员邮箱
      #CMD_PASSWORD: "123456"  # 设置管理员密码
      CMD_ALLOW_ORIGIN: "*"
      CMD_ALLOW_ANONYMOUS: "false"
      CMD_ALLOW_REGISTRATION: "false"  # 启用用户注册
    depends_on:
      - mysql
    networks:
      - hackmd-network
    restart: always

volumes:
  mysql_data:

networks:
  hackmd-network:
    driver: bridge

```