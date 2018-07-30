Running Whppt requires an instance configuration that maintains all the dependencies and project configuration.

```
{
  db: ElasticDB(elastic_config),
  projects: [project],
  security: {
    token: {
      // this will be used by JWT
      secret: "topsecret", // suggestion is to use a 256bit string here
      issuer: "ExampleApp",
      audience: "example.com"
    },
    rootUser: {
      id: "root",
      password: "changeit"
    }
  }
}
```

## db

The db is a database client instance. It is used for overall Whppt configuration that is stored in the database.

## projects

The projects array configures all the project that Whppt knows about. We recommend splitting these configurations into their own files for maintainability.

## security

The security option defines the token and user. Currently Whppt only support this one user. More users comming soon.

### token

Tokens are used to create JWT tokens that are stored in the browsers local storage or returned by the graph.
See [jwt](https://jwt.io/) for more info.

### rootUser

The default user. This should be set to a strong password.
