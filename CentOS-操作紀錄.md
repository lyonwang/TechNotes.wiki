# docker 私有倉庫
## 建置
```
sudo docker run -d -p 5000:5000 --restart always --name registry registry:2
```
## 推送 push 映像檔 (docker image)
新增 tag
```
sudo docker tag source_image_name new_image_name(例如在 registory 所在機器: localhost:5000/name => localhost:5000/hello-world)
sudo docker push localhost:5000/hello-world
```

# linux 發行版本

```
sudo cat /etc/os-release
```

# Create Sudo user
- wheel group for suder
```bash
adduser username
passwd username
usermod -aG wheel username
su - username
```