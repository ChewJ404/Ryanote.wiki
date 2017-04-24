#### Linux下端口映射工具RINETD  
配置方法如下：  
`wget http://www.boutell.com/rinetd/http/rinetd.tar.gz&&tar -zxvf rinetd.tar.gz&&cd rinetd`  
`sed -i 's/65536/65535/g' rinetd.c `  （修改端口范围，否则会报错）  
`mkdir /usr/man&&make&&make install`
创建配置文件  
`cat >>/etc/rinetd.conf <<end`  
`# allow 192.168.2.*`  
`# deny 192.168.1.*`  
`# bindadress bindport connectaddress connectport`  
`0.0.0.0 3306 xxxx.rds.aliyuncs.com 3306`  
`logfile /var/log/rinetd.log`  
`end`  

`echo rinetd >>/etc/rc.local`  
启动程序：rinetd  
查看是否启动成功：`netstat -tanulp|grep rinetd`
加入开机启动：  
`vi /etc/rc.d/rc.local`  
加入`/usr/sbin/rinetd`  