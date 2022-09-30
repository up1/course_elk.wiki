## Logstash

```
$./bin/logstash -f sample.conf
```

File sample.conf
```
input {
  stdin {
    id => "demo01"
  }
}

filter {
	mutate {
		remove_field => [ "event" ]
	}
	grok {
        match => {
          "message" => "%{USERNAME:name} %{USERNAME:nickname} %{NUMBER:age}"
        }
    }

	if "_grokparsefailure" not in [tags] {
		mutate {
			add_field => { "case" => "success" }
		}
		mutate {
			remove_field => [ "message" ]
		}
		mutate {
			convert => {
				"age" => "integer"
			}
		}
	}

	if "_grokparsefailure" in [tags] {
		mutate {
			add_field => { "case" => "error_01" }
		}
		mutate {
			remove_field => [ "tags" ]
		}
	}

}

output {
  stdout {}
}
```

**Output with Elasticearch 8.4.2**
```
output {
  stdout {}
  elasticsearch {
	ssl => true
	ssl_certificate_verification => false
	user => "elastic"
	password => "your password"
        index => "logstash-%{+yyyy.MM.dd}"
  }
}
```

**Onput with Beats**
```
input {
  beats {
    port => 5044
  }
}
```

## Filebeat

File `demo01.yml`
```
filebeat.inputs:
- type: filestream
  id: demo_beat
  paths:
    - /Users/somkiat/data/slide/elasticsearch/ELK-course/software/8.4.2/filebeat-8.4.2-darwin-x86_64/demo.log

output.logstash:
  hosts: ["127.0.0.1:5044"]
```

Run
```
$filebeat -e -c demo01.yml
```