The Whppt Elasticsearch client allows Whppt to use Elasticsearch as its database. It uses the Elasticsearch js library and implements all the methods Whppt needs to function.

## Using the ElasticDB client.

### Creating a client instance

```
import ElasticDB from "whppt-cms/ElasticDB";
const options = {
  ...
  db: ElasticDB(elastic_config)
  ...
}
```

### Configuration

The client uses the Elasticsearch js libraries configuration options. You can see more here: [Docs](https://www.elastic.co/guide/en/elasticsearch/client/javascript-api/current/index.html?utm_source=recordnotfound.com)
eg:
```
{
  host: [{
    host: 'localhost',
    auth: 'elastic:changeme',
    protocol: 'http',
    port: 9200
  }],
  log: 'error'
}
```

Comming Soon ...
How to implement a Whppt db client.