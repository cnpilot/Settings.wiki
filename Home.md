
`docker run --restart=always --name=emby-nginx --hostname=emby-nginx -p 8095:80 --net=bridge -v /mnt/user/appdata/emby-nginx:/etc/nginx -v /tmp/dockernginx/cache:/tmp/dockernginx/cache -v /tmp/dockernginx/tmp:/tmp/dockernginx/tmp -d nginx`

> docker run --restart=always --name=emby-nginx --hostname=emby-nginx -p 8095:80 --net=bridge -v /mnt/user/appdata/emby-nginx:/etc/nginx -v /tmp/dockernginx/cache:/tmp/dockernginx/cache -v /tmp/dockernginx/tmp:/tmp/dockernginx/tmp -d nginx

### **安装Rclone：**

`curl https://rclone.org/install.sh | bash`

> curl https://rclone.org/install.sh | bash
