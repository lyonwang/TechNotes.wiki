- 用以下查看各 elasticsearch node 有哪些 index 是 red
```
http://192.168.20.53:9200/_cat/indices?health=red
```
- 用以下指令清除 red 的 indeices
```
curl -XDELETE '192.168.20.52:9200/[index]?pretty'
```
- 用第一步確認所以 red index 都已清除
- 確認 cluster 是否回復正常
```
http://192.168.20.53:9200/_cluster/health
```
-Elasticsearch 使用多少空間
```
sudo du -hs /var/lib/elasticsearch
```