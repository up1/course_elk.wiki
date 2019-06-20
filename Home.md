Welcome to the course_elk wiki!

## Grok of elasticsearch.log
```
^\[%{TIMESTAMP_ISO8601:timestamp}\]\[%{LOGLEVEL:severity} \]\[%{GREEDYDATA:role}[\s\S]+\] \[%{DATA:hostname}\] %{GREEDYDATA:message}
```
