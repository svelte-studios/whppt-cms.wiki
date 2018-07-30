Installing Whppt is done via npm:

`npm i -S whppt-cms`

The import it into your project:

`import whppt from 'whppt-cms'`

Then hook up the routes in your app:

```
for (var i = 0; i < whppt.$routes.length; i++) {
  app.use("/whppt", whppt.$routes[i]);
}
```