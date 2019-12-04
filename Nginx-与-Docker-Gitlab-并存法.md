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

# Nginx.conf
```config
http {
...
    upstream 192.168.10.51 {
        server 172.17.0.3:880;
    }
...
}
```

# 外部存取
```
http://192.168.10.51:880
```