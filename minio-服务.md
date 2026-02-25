## docker-compose 文件

```yaml
version: '3.8'

services:
  minio:
    # 选择镜像版本，建议指定具体版本号而非latest以保持稳定，例如：minio/minio:RELEASE.2024-02-06T00-01-12Z
    image: minio/minio:latest
    container_name: minio-server
    ports:
      # API 端口：用于应用程序连接（例如SDK、客户端）
      - "9000:9000"
      # 控制台端口：用于浏览器访问图形化管理界面
      - "9001:9001"
    environment:
      # MinIO 管理员用户名（最少3个字符）
      MINIO_ROOT_USER: minioadmin
      # MinIO 管理员密码（最少8个字符）
      MINIO_ROOT_PASSWORD: minioadmin
    volumes:
      # 将本地目录挂载到容器内的数据存储目录，用于持久化保存数据
      # 根据您提供的路径修改为：/Users/liwei/app/docker/minio/data
      - /Users/liwei/app/docker/minio/data:/data
      # 可选：挂载配置文件目录
      # 根据您提供的路径修改为：/Users/liwei/app/docker/minio/config
      - /Users/liwei/app/docker/minio/config:/root/.minio
    command: server /data --console-address ":9001"
    # 健康检查（可选），确保服务启动后自动检测状态
    healthcheck:
      test: ["CMD", "mc", "ready", "local"]
      interval: 30s
      timeout: 20s
      retries: 3
    restart: unless-stopped
    networks:
      - minio-network

# 定义网络（可选，但有助于服务间通信隔离）
networks:
  minio-network:
    driver: bridge
```

## 启动服务

* 启动：`podman-compose up -d`


* 访问服务：

  * 控制台地址：http://localhost:9001

  * 登录凭证：用户名 `minioadmin` / 密码 `minioadmin`

API 地址：http://localhost:9000（用于应用程序连接）

如果您需要修改用户名和密码，请更改环境变量中的 `MINIO_ROOT_USER` 和 `MINIO_ROOT_PASSWORD` 值。

## 设置存储桶为公开

```
# 设置别名，默认「local」的用户名和密码为空
podman exec 654e90abf747 mc alias set local http://localhost:9000 minioadmin minioadmin
# 列出所有别名
podman exec 654e90abf747 mc alias list
# 设置匿名可访问
podman exec 654e90abf747 mc anonymous set public local/suanfa8

# 删除别名
podman exec 654e90abf747 mc alias remove suanfa8
```

参考资料：https://min-io.cn/docs/minio/linux/reference/minio-mc/mc-alias-remove.html

## 创建访问密钥

```
podman exec 654e90abf747 mc admin accesskey create local/
```

控制台返回：

```
Access Key: 5MEPBPTFDHL4E292Y698
Secret Key: DmkvEy1wTSYABz+zGeWpPKzJzdPrc+2pLuAIbf6K
Expiration: NONE
Name:
Description:
```


## 常用命令总结

新设置的存储桶以后，只需要执行以下命令，就可以把存储桶设置为「公开」。


```
podman exec 654e90abf747 mc anonymous set public local/crazy
```

**说明**

* `local` 为仓库的别名
* `crazy` 为存储桶名


## Linux 操作（腾讯云测试服务器）

停止服务

```
sudo systemctl stop minio
```
