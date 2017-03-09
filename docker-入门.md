docker 
# -----安装 docker----
* `$ which curl`
* `$ curl -fsSL https://get.docker.com/ | sh`
* `$ docker version`

-------------------


# -----安装 docker machine----
* `$ curl -L https://github.com/docker/machine/releases/download/v0.10.0/docker-machine-`uname -s`-`uname -m` >/tmp/docker-machine &&
   chmod +x /tmp/docker-machine &&
   sudo cp /tmp/docker-machine /usr/local/bin/docker-machine`
* `$ docker-machine version`
* > create/rm 创建和删除一个docker machine
* > start/stop/restart/kill 起停一个docker machine
* > active/config/env/inspect/ip/ls/status/url 获取信息
