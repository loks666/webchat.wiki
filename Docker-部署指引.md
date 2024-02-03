# WebChat Docker部署指南

本文档将指导你如何使用Docker部署WebChat。

## 前置条件

首先，你需要在你的机器上安装Docker。如果你还没有安装Docker，可以参考以下教程进行安装：

当然可以，以下是在各个操作系统中安装Docker的步骤：

## 在Ubuntu上安装Docker

1. 更新你的系统，并安装必要的软件包，这些软件包让你的系统能通过HTTPS使用存储库：

```bash
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
```

2. 添加Docker的官方GPG密钥：

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

3. 添加Docker存储库：

```bash
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

4. 更新你的系统，并安装Docker CE：

```bash
sudo apt-get update
sudo apt-get install docker-ce
```

5. 验证Docker是否正确安装：

```bash
sudo docker run hello-world
```

## 在Windows上安装Docker

1. 访问[Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)下载Docker Desktop安装器。

2. 双击安装器并按照提示进行操作。在安装过程中，你需要启用Hyper-V Windows功能。

3. 安装完成后，Docker Desktop将自动启动。查找Docker图标在系统托盘中，确保状态显示为"running"。

4. 打开命令提示符并运行以下命令来验证安装：

```bash
docker run hello-world
```

## 在Mac上安装Docker

1. 访问[Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)下载Docker Desktop安装器。

2. 打开下载的`.dmg`文件，然后将Docker应用拖放到你的应用程序文件夹中。

3. 打开Docker应用，你将在任务栏看到一个鲸鱼图标，表示Docker正在运行。

4. 打开终端并运行以下命令来验证安装：

```bash
docker run hello-world
```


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