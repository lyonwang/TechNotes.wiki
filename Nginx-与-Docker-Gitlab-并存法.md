# Gitlab
```sh
sudo docker run -d \
                -e GITLAB_OMNIBUS_CONFIG="external_url 'http://192.168.10.51:880/'; gitlab_rails['lfs_enabled'] = true;gitlab_rails['gitlab_shell_ssh_port'] = 822" \
                --ip 172.17.0.3 \
                --name gitlab \
                --restart always \
                -v /srv/gitlab/config:/etc/gitlab \
                -v /srv/gitlab/logs:/var/log/gitlab \
                -v /srv/gitlab/data:/var/opt/gitlab \
                gitlab/gitlab-ce:latest
```

# Nginx config
```config
server {
    listen       880;  #我的gitlab一般使用880端口访问
    server_name  192.168.10.51;

    location / {
        root  html;
        index index.html index.htm;
        proxy_pass http://172.17.0.3; #这里与前面设置过的端口一致
    }
}
```

# 外部存取
```
http://192.168.10.51:880
```