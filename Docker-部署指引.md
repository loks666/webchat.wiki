# WebChat Docker部署指南

本文档将指导你如何使用Docker部署WebChat。

## 前置条件

首先，你需要在你的机器上安装Docker。如果你还没有安装Docker，可以参考以下链接进行安装：

- [在Ubuntu上安装Docker](https://docs.docker.com/engine/install/ubuntu/)
- [在Windows上安装Docker](https://docs.docker.com/docker-for-windows/install/)
- [在Mac上安装Docker](https://docs.docker.com/docker-for-mac/install/)

安装完成后，可以通过运行以下命令来验证Docker是否已经成功安装：

```bash
docker --version
```

输出应该显示Docker的版本信息。

## 部署WebChat

WebChat提供了Docker镜像，可以在几分钟内构建自己的聊天服务，无需任何基础知识。

### 使用Docker部署

我们提供了Docker镜像，供你在自己的私有设备上部署WebChat服务。使用以下命令即可使用一键启动WebChat服务：

```bash
docker run -d --name webchat -p 8101:8101 general9527/webchat:customer
```

注意：请将你的数据库root密码和redis修改为loks666，程序才能正确使用，如果你的mysql和redis都是使用容器启动的，那么需要使用--network选项来指定网络。

```bash
docker run -d --name webchat --network ‘你的网络名’ -p 8101:8101 general9527/webchat:customer
```

### 使用Docker-compose部署

如果你已经有了mysql和redis服务，可以选择使用Docker-compose进行部署。首先，你需要在你的项目根目录创建一个名为`docker-compose.yml`的文件，并添加以下内容：

```yaml
version: '3.8'
volumes:
  mysql:
  redis:

services:
  webchat:
    image: general9527/webchat:customer
    container_name: webchat
    ports:
      - "8101:8101"
    volumes:
      - ./webchat/application.yml:/src/main/resources/application.yml
      - ./webchat/application-dev.yml:/src/main/resources/application-dev.yml
    networks:
      - chat_network

networks:
  chat_network:
    name: chat_network
```

部署前请将application-dev.yml中redis和mysql的配置改为自己的配置。然后，运行以下命令启动你的服务：

```bash
docker-compose up -d
```

至此，你已经成功使用Docker部署了WebChat。你可以通过访问`http://localhost:8101`来访问你的WebChat服务。