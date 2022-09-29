# Workshop

## 1. Search data by default
```
POST product/_doc/1
{
  "name": "ชั้นวาง ทีวี",
  "price": 1000,
  "rank": 10
}

POST product/_doc/2
{
  "name": "Samsung QLED ทีวี รุ่น QA55Q7HDR 10",
  "price": 15000,
  "rank": 10
}

POST product/_doc/3
{
  "name": "ทีวี Samsung QLED ทีวี รุ่น QA55Q7HDR 10",
  "price": 15000,
  "rank": 10
}

GET product/_search
{
  "query": {
    "term": {
      "name": {
        "value": "ทีวี"
      }
    }
  }
}
```

## 2. Search data by [function score](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-function-score-query.html)
```
GET product/_search
{
  "query": {
    "function_score": {
      "query": {
        "term": {
          "name": {
            "value": "ทีวี"
          }
        }
      },
      "functions": [
        {
          "field_value_factor": {
            "field": "rank"
          }
        }
      ]
    }
  }
}
```

## 3. Boosting score
* [Boosting query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-boosting-query.html)
* [Booting query with term](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-term-query.html)