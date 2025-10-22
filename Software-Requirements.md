# Software requirements
* [VS Code](https://code.visualstudio.com/)


## 1. Docker desktop in localhost
* https://www.docker.com/products/docker-desktop/

## 2. Install Elasticsearch and Kibana in localhost
* https://github.com/elastic/start-local

```
$curl -fsSL https://elastic.co/start-local | sh

  ______ _           _   _      
 |  ____| |         | | (_)     
 | |__  | | __ _ ___| |_ _  ___ 
 |  __| | |/ _` / __| __| |/ __|
 | |____| | (_| \__ \ |_| | (__ 
 |______|_|\__,_|___/\__|_|\___|
-------------------------------------------------
🚀 Run Elasticsearch and Kibana for local testing
-------------------------------------------------

ℹ️  Do not use this script in a production environment

⌛️ Setting up Elasticsearch and Kibana v9.1.3-arm64...

- Generated random passwords
- Created the elastic-start-local folder containing the files:
  - .env, with settings
  - docker-compose.yml, for Docker services
  - start/stop/uninstall commands
- Running docker compose up --wait
```

## 3. Deploy an Elasticsearch cluster
* https://www.elastic.co/docs/deploy-manage/deploy/self-managed/installing-elasticsearch

  * Download [Elasticsearch](https://www.elastic.co/downloads/elasticsearch)
  * Download [Kibana](https://www.elastic.co/downloads/kibana)
  * Download [Logstash](https://www.elastic.co/downloads/logstash)
  * Download [File beats](https://www.elastic.co/beats/filebeat)