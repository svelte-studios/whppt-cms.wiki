Currently projects in Whppt are configured using a configuration file. In the future we aim to have the configuration in the database.

## Options

```
const options = {
  id: "test",
  key: "test123",
  name: "Test",
  db: ElasticDB(elastic_config),
  cloudinary: { cloud_name: "", api_key: "", api_secret: "" },
  types: [{ ... }]
};
```

### id

The id option gives your a unique string that is used in Whppt urls (UI and GraphQL) to identify your project.

### key

The key option is a legacy option replaced by id. If you are not supporting an older version of Whppt it can be ignored.

### name

The name option is the name of your project that is displayed in the UI.

### db

The db option is the database client used for the project.

Whppt currently supports an Elasticsearch client out the box. See [here](https://github.com/svelte-studios/whppt-cms/wiki/ElasticDB-Client) for how to use configure the client. To implement your own client you can see the source code for how the Elasticsearch client is implemented. Documentation on how to build a client will be comming soon.

### cloudinary

The cloudinary option is the Cloudinary configuration used with the Cloudinary image store. Currently Whppt only supports a Cloudinary image store. Others to come soon.

### types

The types option is where you specify the different types support in your project. See [here](https://github.com/svelte-studios/whppt-cms/wiki/Types) for how to configure types.