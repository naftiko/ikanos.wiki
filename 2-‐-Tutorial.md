**Introduction**

In Naftiko, each capability is a coarse grained piece of domain that empowers developers to reuse existing APIs and data, compose multiple capabilities for specific consumption use cases such as context engineering for AI applications.

The framework is designed with an hexagonal, port & adapters architecture in mind, making it extensible and polyglot.

Capabilities are declared using simple YAML files, which is then used to configure the runtime engine packaged as a lightweight Docker container. While the framework itself is developed in Java and can be extended to support new protocols, regular users don't need to be Java developers to take advantage of it.

**TODO**
Incremental steps to understand core features of the framework

## 1. My first capability

IDEA: Edit a capability returning "Hello, World!" as constant via its API Server adapter to show basic spec, running and invoking a capability via Docker or CLI.

## 2. Forwarding API resource

IDEA: Use a mocked Notion API and access it via a forward resource of the API server

## 3. Encapsulating HTTP source

IDEA: Remove the need to forward the Notion-Version header and the authentication credential via the API server adapter, encapsulating those in the HTTP client adapter.

## 4. Structured API resource

IDEA: Define a capability that turns a generic Notion API data source into a proper domain API

## 5. Passing environment variables

IDEA: Instead of setting up the Notion API key manually in the YAML, pass it via an environment variable with proper "in" value ("environment")

## 6. Multi-steps implementation

IDEA: ?

## 7. Raw data conversion

IDEA: ?

## 8. Contract-first capability

IDEA: ?

## 9. Advanced lookup

IDEA: ?
