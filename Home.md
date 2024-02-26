
`docker run --restart=always --name=emby-nginx --hostname=emby-nginx -p 8095:80 --net=bridge -v /mnt/user/appdata/emby-nginx:/etc/nginx -v /tmp/dockernginx/cache:/tmp/dockernginx/cache -v /tmp/dockernginx/tmp:/tmp/dockernginx/tmp -d nginx`

> docker run --restart=always --name=emby-nginx --hostname=emby-nginx -p 8095:80 --net=bridge -v /mnt/user/appdata/emby-nginx:/etc/nginx -v /tmp/dockernginx/cache:/tmp/dockernginx/cache -v /tmp/dockernginx/tmp:/tmp/dockernginx/tmp -d nginx

### **安装Rclone：**

`curl https://rclone.org/install.sh | bash`

> curl https://rclone.org/install.sh | bash

### **安装alist**

> curl -fsSL "https://alist.nn.ci/v3.sh" | bash -s install

访问地址：http://YOUR_IP:5244/
98e23cfaa48f33fe470b718db62ccccb6c062593
配置文件路径：/opt/alist/data/config.json
nano /opt/alist/data/config.json
---------如何获取密码？--------
先cd到alist所在目录:
cd /opt/alist
随机设置新密码:
./alist admin random
或者手动设置新密码:
./alist admin set NEW_PASSWORD
docker exec -it alist ./alist admin random