# GraphQL Mesh Plus
GraphQL Mesh Plus is a plugin-based framework in nodejs that allows you to compose a graphql schema declaratively in a yaml file. It is heavily inspired by [GraphQL Mesh](https://github.com/Urigo/graphql-mesh) and offers much of the same functionality, but it additionally allows you to write your own plugins with arbitrary configurations.

### How it Works
This framework uses the concept of handlers, transforms, and mergers from graphql-mesh. We call these `plugins`. Your `.meshrc.yaml` file has the following structure:
```yaml
plugins:
  - [plugin name]: [path to plugin module]

mesh*:
  name*: "MeshName"
  merger:
    [merger name]:
      [merger config]
  sources*:
    - name*: "SourceName1"
      handler:
        [handler name]*:
          [handler config]
      transforms:
        - [transform name]:
            [transform config]
    - name*: "SourceName2"
      merger: ...
      sources*: ...
      transforms: ...
  transforms:
    - [transform name]:
        [transform config]
```
*The fields with a `*` are required.

GraphQL Mesh Plus will load each plugin from the paths provided under the `plugins` field and pass in their respective configurations. It will then use these plugins to compose a graphql schema. Note how a source can either contain a handler, or it can contain a merger with additional sources. This allows you to nest graphql mesh configurations to any depth.

Plugins are functions in js and have the following type:
```js
(options: {...}) => GraphQLSchema | Promise<GraphQLSchema>
```
*For more details, see the [custom plugins page](https://github.com/jakeblaxon/graphql-mesh-plus/wiki/Custom-Plugins).*

Each plugin returns a graphql-js schema that represents the composed schema(s) up to that point. For example, if you write a transform plugin, you will need to apply the transform to `options.schema` yourself within the plugin and return the resulting schema.

### Example
Start by creating your  `.meshrc.yaml` file. In this example, we will create a graphql schema from a postgres db and apply a prefix to each type.
```yaml
mesh:
  name: Example
  sources:
    - name: World
      handler:
        postgres:
          connectionString: postgres://postgres:postgres@localhost:5432/world
          plugins:
            - "@graphile-contrib/pg-simplify-inflector"
      transforms:
        - prefix:
            includeRootOperations: true
```
Here we are using the `postgres` handler to load a graphql schema from a postgres db with postgraphile. We pass in the necessary configurations to the handler under the handler's name, which gets passed as `options.config` to the `postgres` plugin. We haven't specified a `plugins` field because GraphQL Mesh Plus offers a postgres handler out of the box (that works the same way as the [posgtres handler](https://graphql-mesh.com/docs/handlers/postgraphile) provided by graphql-mesh).

However, let's say the default postgres handler plugin isn't powerful enough to meet your specifications. You need to pass in additional configuration that it doesn't support. That's okay, we can write our own postgres handler and use that instead:
```yaml
plugins:
  - postgres: ./my-postgres-handler.js

mesh:
  name: Example
  sources:
    - name: World
      handler:
        postgres:
          connectionString: postgres://postgres:postgres@localhost:5432/world
          includePlugins:
            - "@graphile-contrib/pg-simplify-inflector"
          skipPlugins:
            - MutationPlugin
            - SubscriptionPlugin
      transforms:
        - prefix:
            includeRootOperations: true
```
We have now pointed the `postgres` handler name to the custom handler we wrote at `./my-postgres-handler.js`. Since this is our own custom plugin, we can support the configurations we need, and we can now specify that we want to skip generating mutations and subscriptions for our schema.

> This ability to write your own plugins and integrate them into your `.meshrc.yaml` file is the main motivation behind this project, as it gives you the simplicity and ease of `graphql-mesh` but also allows you to add your own customizable behavior if needed. Your plugins can be as detailed and complex as your project requires, and you can also publish them to the npm registry to make them available for others to use.
