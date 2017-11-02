# Elasticsearch
  1. wget https://download.elastic.co/elasticsearch/elasticsearch/elasticsearch-1.7.3.noarch.rpm
  2. sudo rpm -ivh elasticsearch-1.7.3.noarch.rpm
  3. This results in Elasticsearch being installed in /usr/share/elasticsearch/ with its configuration files placed in /etc/elasticsearch and its init script added in /etc/init.d/elasticsearch.
  4. Start/Enable service
```
sudo systemctl start elasticsearch
sudo systemctl enable elasticsearch.service
```
  5. [How To Install and Configure Elasticsearch on CentOS 7](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-centos-7)
  6. [ELASTICSEARCH: LISTEN ALL NETWORK INTERFACES ON CENTOS 7](https://ismailyenigul.wordpress.com/2016/10/13/elasticsearch-listen-all-network-interfaces-on-centos-7/)

# Logstash


# Kibana