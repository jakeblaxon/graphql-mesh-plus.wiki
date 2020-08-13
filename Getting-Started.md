### Installation
GraphQL Mesh Plus comes in multiple packages, which you should install according to your needs.

To get started with the basics, install the following:

```
$ npm install graphql graphql-mesh-plus @graphql-mesh-plus/cli
```

### Basic Usage
GraphQL Mesh Plus works very similarly to graphql-mesh, and you can learn much about how to use it by referencing their [basic usage guide](https://graphql-mesh.com/docs/getting-started/basic-example/).

There are some key differences though. Namely, you can add an optional `plugins` field to your `.meshrc.yaml` file that maps plugin names to their respective path locations.

Let's write a custom handler. We will use the `@graphql-mesh/openapi` handler as our base, but we will put it into the form of a plugin that graphql-mesh-plus expects.

```js
// plugins.js

const openApiHandler = require("@graphql-mesh/openapi");
const InMemoryLRUCache = require("@graphql-mesh/cache-inmemory-lru");
const { wrapSchema } = require("@graphql-tools/wrap");

exports.openApi = (options) =>
  openApiHandler
    .getMeshSource({
      name: options.sourceName,
      config: options.config,
      cache: new InMemoryLRUCache(),
    })
    .then((result) =>
      wrapSchema({
        schema: result.schema,
        executor: result.executor,
        subscriber: result.subscriber,
      })
    );
```

Here we export `openApi`, which is a function that takes in an `options` object and returns a schema promise based on those options. Our `.meshrc.yaml` file should look like the following:

```yaml
plugins:
  - openapi: "plugins#openApi"

mesh:
  name: Mesh
  handler:
    openapi:
      source: https://api.apis.guru/v2/specs/wikimedia.org/1.0.0/swagger.yaml
```

Because we map the plugin name `openapi` to the function found at `plugins#openApi`, graphql-mesh-plus knows to call this function as a handler and pass in the custom configuration underneath the handler name as `options.config`. We can host this schema through the command line simply by running `npx mesh serve`.

### Advanced Usage
The `graphql-mesh-library` exports the following function:
```ts
function loadMesh(options?: {
  config?: MeshConfig;
  configName?: string;
  dir?: string;
  pluginLoader?: PluginLoader;
}): Promise<GraphQLSchema>
```
This function allows you to create a graphql schema built by graphql-mesh-plus. If you pass in nothing for the `options` parameter, the function will automatically look in your project's root directory for a `.meshrc.yaml` file and load it. You can specify the file name and path with `configName` and `dir` respectively. You can also directly pass in a `config` object, which is the json object that the yaml file represents. If you'd like to override the plugin mapping, you can pass in your own `pluginLoader` object. This allows you to call plugins that are already loaded in the execution context, so you don't need to load them from a file path.

The main structure of your `.meshrc.yaml` file revolves around the `source` configuration object, which has the following type:
```ts
export type PluginConfig = string | Record<string, any>;

export type HandlerSourceConfig = {
  name: string;
  handler: PluginConfig;
  transforms?: PluginConfig[];
};

export type MergerSourceConfig = {
  name: string;
  sources: SourceConfig[];
  merger?: PluginConfig;
  transforms?: PluginConfig[];
};

export type SourceConfig = HandlerSourceConfig | MergerSourceConfig;
```
Notice how a source can either contain a single handler, or it can contain a merger that merges together several sources within it. Your overall `.meshrc.yaml` file therefore has the following type:
```ts
export type MeshConfig = {
  mesh: SourceConfig;
  plugins?: Record<string, string>[];
};
```
As long as you structure your `.meshrc.yaml` file in this way, you shouldn't encounter any validation problems.