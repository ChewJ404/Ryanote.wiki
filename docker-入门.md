docker 
# -----安装 docker----
* `$ which curl`
* `$ curl -fsSL https://get.docker.com/ | sh`
* `$ docker version`

-------------------


# -----安装 docker machine----
linux
* `$ curl -L https://github.com/docker/machine/releases/download/v0.10.0/docker-machine-`uname -s`-`uname -m` >/tmp/docker-machine &&
   chmod +x /tmp/docker-machine &&
   sudo cp /tmp/docker-machine /usr/local/bin/docker-machine`
* `$ docker-machine version`
* > create/rm 创建和删除一个docker machine
* > start/stop/restart/kill 起停一个docker machine
* > active/config/env/inspect/ip/ls/status/url 获取信息

windows
* 下载 [docker_toolbox](https://www.docker.com/products/docker-toolbox)
* 下载 [boot2docker](https://github.com/boot2docker/boot2docker/releases) 移到指定文件夹
* 下载 [docker-machine](https://github.com/docker/machine/releases/download/v0.10.0/docker-machine-Windows-x86_64.exe) 移到指定文件夹

* `$ if [[ ! -d "$HOME/bin" ]]; then mkdir -p "$HOME/bin"; fi && \`
  `curl -L https://github.com/docker/machine/releases/download/v0.10.0/docker-machine-Windows-x86_64.exe > "$HOME/bin/docker-machine.exe" && \`
  `chmod +x "$HOME/bin/docker-machine.exe"`
# docker-machine 指令
* `docker-machine ls`   查看docker 
* `docker-machine create --driver virtualbox kellie`      创建docker
* `docker-machine env kellie`              显示连接到某个主机需要的环境变量
* `docker run hub.c.163.com/library/busybox:latest echo hello world`
# docker machine 实际操作------
* `docker images`  查看docker 镜像
* `docker pull hub.c.163.com/library/nginx:latest`   下载镜像
* `docker rmi -f  IMAGE ID`  根据 ID 删除 指定镜像
* `docker run -p 8080:80 --name nginx_web -it hub.c.163.com/library/nginx /bin/bash`  进入docker  --
   ctrl +p   ctrl +q  退出容器
* `docker ps -a `查看容器列表    `docker stop CONTAINER_ID` 停止容器,`docker rm CONTAINER_ID` 删除容器
* `docker attach nginx_web ` 进入容器

创建镜像
* `docker build -t cloudcomb/nginx:1.0 .` 进入Dockerfile 文件夹目录 创建一个名为cloudcomb/nginx的镜像
* `docker-machine create --driver generic --generic-ip-address=192.168.0.106  --generic-ssh-key ~/.ssh/id_rsa local_web` 创建远程的docker-machine
