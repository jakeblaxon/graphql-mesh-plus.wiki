# Getting Started

### Installation
GraphQL Mesh Plus comes in multiple packages, which you should install according to your needs.

To get started with the basics, install the following:

```
$ npm install graphql @graphql-mesh-plus/runtime @graphql-mesh-plus/cli
```

Then, you need to install a Mesh handler or write your own, according to your API needs. Several Mesh plugins are provided in the `packages` directory, and you can learn more about by reading their individual readmes.

For example, if you wish to use OpenAPI handler, install the handler that matches your needs:

```
$ nom install graphql @graphql-mesh-plus/openapi
```

Then, this handler will be available for you to use in your config file.

### Basic Usage
GraphQL Mesh Plus works very similarly to graphql-mesh, and you can learn much about how to use it by referencing their [basic usage guide](https://graphql-mesh.com/docs/getting-started/basic-example/).

There are some key differences though. Namely, you can add an optional `plugins` field to your `.meshrc.yaml` file that maps plugin names to their respective path locations.

```yaml
plugins:
  - openapi: "@graphql-mesh-plus/openapi"

mesh:
  sources:
    - name: Wiki
      handler:
        openapi:
          source: https://api.apis.guru/v2/specs/wikimedia.org/1.0.0/swagger.yaml
```

In the case above, the `plugins` mapping is optional, because graphql-mesh-plus knows to automatically look for a plugin at the `@graphql-mesh-plus/[plugin name]` path. Let's add a custom transform plugin to our mesh.

```js
// src/transforms.js

exports.removeRootTypes = options => {

}
```
```yaml
plugins:
  - openapi: "@graphql-mesh-plus/openapi"
  - removeRootTypes: "./src/transforms#removeRootTypes"

mesh:
  sources:
    - name: Wiki
      handler:
        openapi:
          source: https://api.apis.guru/v2/specs/wikimedia.org/1.0.0/swagger.yaml
      transforms:
        - removeRootTypes:
            rootTypes:
              - Mutation
              - Subscription
```