1 先下载 centos7 ios 镜像
http://mirrors.aliyun.com/centos/7/isos/x86_64/
2 下载 软碟通 然后 写入硬盘映像
https://cn.ultraiso.net/
3 U盘启动 进入3行安装页面然后 按E 将  
`setparams 'Install CentOS Linux 7`   
`linuxefi /images/pxeboot/vmlinuz inst.stage2=hd:LABEL=CentOS\x207\x20x86_64 xdriver=vesa nomodeset quiet`  
`initrdefi /images/pxeboot/initrd.img`  
改为  
`setparams 'Install CentOS linux 7'`  
`linuxefi /images/pxeboot/vmlinuz`  linux dd nomodeset quiet  
`initrdefi /images/pxeboot/initrd.img`   
再按 ctrl+x 查看 U盘 盘号  
`setparams 'Install CentOS Linux 7'`  
`linuxefi /images/pxeboot/vmlinuz inst.stage2=hd:/dev/sdd4 nomodeset quiet`  
`initrdefi /images/pxeboot/initrd.img`  
再按 ctrl+x   安装
二:配置网络  
1 cd /etc/sysconfig/network-scripts/
vim ifcfg-enp0s3  

`TYPE=Ethernet`  
`BOOTPROTO=static`  
`IPADDR=192.168.1.101`  
`NETMASK=255.255.255.0`  
`NETWORK=192.168.1.0`  
`NAME=enp0s3`  
`DEVICE=enp0s3`  
`ONBOOT=yes`  
`DNS1=114.114.114.114`  

保存 然后重启网络服务systemctl restart network  

ping baidu.com  测试是否成功  