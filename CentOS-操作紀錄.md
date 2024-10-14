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