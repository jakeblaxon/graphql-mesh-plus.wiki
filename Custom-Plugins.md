Mesh plugins come in 3 forms.

### Handler Plugins
A handler plugin has the following type:
```ts
type HandlerPlugin = (options: {
  action: "Handle";
  sourceName: string;
  loader: PluginLoader;
  config: any;
}) => GraphQLSchema | Promise<GraphQLSchema>;
```
`options.config` is the yaml object underneath the handler name in the `mesh.yaml` file.

### Transform Plugins
A transform plugin has the following type:
```ts
type TransformPlugin = (options: {
  action: "Transform";
  sourceName: string;
  schema: GraphQLSchema;
  loader: PluginLoader;
  config: any;
}) => GraphQLSchema | Promise<GraphQLSchema>;
```
`options.schema` is the current schema to transform. This plugin should output the transformed schema.

### Merger Plugins
A merger plugin has the following type:
```ts
type MergerPlugin = (options: {
  action: "Merge";
  sources: { name: string; schema: GraphQLSchema }[];
  loader: PluginLoader;
  config: any;
}) => GraphQLSchema | Promise<GraphQLSchema>;
```
`options.sources` is a list of schemas with their corresponding names to merge together.

### Design Considerations
The plugin should wrap everything into the schema, including the resolvers, executor, and subscriber. If you need to add to a request's context object, make it as isolated as possible. Consider using symbols instead of strings as context keys to avoid any chance of namespace collisions. Since no context builder is provided by the framework, you will need to use a technique that adds to the context dynamically at runtime, such as composing the resolvers to check if the context contains the required objects in question and adds them if not.

### Details
Plugins get called in their proper contexts based on their mappings and locations in your `mesh.yaml` file. The `options.config` object is always the object represented by the yaml configuration directly under the plugin name. If there is no configuration and the plugin name is a string, this value is `null`.

> `options.loader` is the plugin loader for this mesh context. It is an object that contains the plugin mappings specified in `mesh.yaml`. It offers a `loadPlugin(pluginName: string)` function that returns the actual plugin function itself. You shouldn't need to use this ever unless you are writing a plugin that extends the framework's capabilities (such as loading a schema from an external mesh file but using the plugin mapping of the original mesh file).