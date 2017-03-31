rsync inotify 实时同步

### 1、环境及相关软件介绍  
操作系统：CentOS-7  
源服务器（主推送）：139.129.97.124  
目标服务器（副备份）：118.190.47.106.22  

### 2、（副备份)服务器安装与配置

`# sudo yum install rsync    #centos系统默认已安装`  

`# cat /etc/rsyncd.conf`  

***
`uid = root`  
`gid = root`  
`use chroot = no #不使用chroot，不用root权限`  
`max connections =0`  
`log file =/var/log/rsyncd.log`  
`pid file =/var/run/rsyncd.pid`  
`lock file=/var/run/rsyncd.lock`  

`[home] #模块名，在源服务器指定这个名字`  
`path =/home/test_tongbu/  #备份目录`  
`read only = no #设置本地备份目录为读写权限`  
`list =false`  
`hosts allow =*`  
`auth users =root  #指定数据同步用户`  
`secrets file = /etc/rsync.password  #指定数据同步用户信息文件`  

***


 #创建认证文件

`# sudo vim /etc/rsync.password`  
`root:123456      #格式是用户名：密码`  
`# sudo chmod 600 /etc/rsyncd.pass      #属主要有权限读这个文件，否则会报没权限`  

`* rsync daemon #启动rsync `  
 
`#，查看是否启动，有rsync监听端口说明正常：`  
`# sudo netstat -antp |grep rsync`  
`tcp        0      0 0.0.0.0:873             0.0.0.0:*               LISTEN      20097/rsync   `  
`tcp6       0      0 :::873                  :::*                    LISTEN      20097/rsync   `   
### 3、（主推送）服务器安装与配置
`# sudo vi /etc/rsyncd.pass`  
`123456     #只写密码`  
`# sudo chmod 600/etc/rsyncd.pass`  
#基本配置完成，测试否能推送
rsync -avzP --password-file=/etc/rsync.password --delete /home/test_tongbu/ root@118.190.47.106::home
### 4、（主推送）安装inotify-tools    
`yum install inotify-tools --enablerepo=epel`    
[backup_to_other](https://github.com/kellieone/Ryanote/blob/master/backup_to_other.sh)  
`bash -x backup_to_other.sh   `  
而后给此脚本执行权限，并执行即可：  
`# chmod u+x /home/backup_to_other.s`  
`# /home/backup_to_other.s &`  
如果想让此功能可以在开机时自动启动，则可以通过如下方式进行：  
`# echo '/home/backup_to_other.s &' >> /etc/rc.d/rc.local`  
`jobs------------查看在后台执行的进程`  
`fg %n----------将后台执行进程n调到前台执行`  
`bg %n---------将在后台挂起的进程，继续执行`  