## Install and config Elasticsearch 8.4.2

Start Elasticsearch server
```
$cd elasticsearch-8.4.2
$./bin/elasticsearch
```

Copy password of user=elastic
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Elasticsearch security features have been automatically configured!
✅ Authentication is enabled and cluster connections are encrypted.

ℹ️  Password for the elastic user (reset with `bin/elasticsearch-reset-password -u elastic`):
  9z80uajlILteU8iO59vt

ℹ️  HTTP CA certificate SHA-256 fingerprint:
  dc326d59e0cfb7315af97fb7c9a2b3184e019fe437732fbf1d7e4b5278f6708b

ℹ️  Configure Kibana to use this cluster:
• Run Kibana and click the configuration link in the terminal when Kibana starts.
• Copy the following enrollment token and paste it into Kibana in your browser (valid for the next 30 minutes):
  eyJ2ZXIiOiI4LjQuMiIsImFkciI6WyIxOTIuMTY4LjEuNDk6OTIwMCJdLCJmZ3IiOiJkYzMyNmQ1OWUwY2ZiNzMxNWFmOTdmYjdjOWEyYjMxODRlMDE5ZmU0Mzc3MzJmYmYxZDdlNGI1Mjc4ZjY3MDhiIiwia2V5Ijoic2NMemhJTUI0aHRGczJtVUxyc2w6OV91NTlBN0tTMEdtX29Jdm9tdlRvdyJ9

ℹ️  Configure other nodes to join this cluster:
• On this node:
  ⁃ Create an enrollment token with `bin/elasticsearch-create-enrollment-token -s node`.
  ⁃ Uncomment the transport.host setting at the end of config/elasticsearch.yml.
  ⁃ Restart Elasticsearch.
• On other nodes:
  ⁃ Start Elasticsearch with `bin/elasticsearch --enrollment-token <token>`, using the enrollment token that you generated.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```

Check server status
```
$curl --cacert $ES_HOME/config/certs/http_ca.crt -u elastic https://localhost:9200

{
  "name" : "Somkiats-MacBook-Pro",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "lOi6zp6LRcK65ozY6GgBqw",
  "version" : {
    "number" : "8.4.2",
    "build_flavor" : "default",
    "build_type" : "tar",
    "build_hash" : "89f8c6d8429db93b816403ee75e5c270b43a940a",
    "build_date" : "2022-09-14T16:26:04.382547801Z",
    "build_snapshot" : false,
    "lucene_version" : "9.3.0",
    "minimum_wire_compatibility_version" : "7.17.0",
    "minimum_index_compatibility_version" : "7.0.0"
  },
  "tagline" : "You Know, for Search"
}
```

### Configuration of Elasticsearch

File `config/elasticsearch.yml`
```
cluster.routing.allocation.disk.watermark.low: 95%
cluster.routing.allocation.disk.watermark.high: 99%
cluster.routing.allocation.disk.watermark.flood_stage: 99%
```


## Install and config Kibana 8.4.2

Start Kibana server
```
$cd kibana-8.4.2
$./bin/kibana

Kibana has not been configured.

Go to http://localhost:5601/?code=721869 to get started.
```






