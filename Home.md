Welcome to this wiki! It contains documentation for Naftiko Framework, the first Open Source project for **Spec-Driven Integration** based on capabilities.

<img src="https://naftiko.github.io/docs/images/technology/architecture_capability.png" width="500">

The framework itself is easy to install and extensible thanks to an hexagonal architecture with port & adapters. Capabilities are declared using **YAML** files, configuring the engine packaged as a **Docker** container. Clients can then consume the capability the **MCP** or **API** server exposed by the capability.

Each integration is a capability, a coarse grained piece of domain that consumes existing HTTP-based APIs, converts data formats like JSON, YAML, Protocol Buffer, XML, CSV and Avro, and composes multiple capabilities to enable better API reusability and efficient context engineering for AI applications.

While the framework itself is developed in Java and can be extended to support new protocols, developers just need to know YAML, JSONPath and Mustache templates to take full advantage of it.

- :ship: [Use cases](https://github.com/naftiko/framework/wiki/Use-Cases)
- :rowboat: [Installation](https://github.com/naftiko/framework/wiki/Installation)
- :sailboat: [Tutorial](https://github.com/naftiko/framework/wiki/Tutorial)
- :anchor: [Specification](https://github.com/naftiko/framework/wiki/Specification)
- :mega: [Releases](https://github.com/naftiko/framework/wiki/Releases)
- :telescope: [Roadmap](https://github.com/naftiko/framework/wiki/Roadmap)
- :nut_and_bolt: [Contribute](https://github.com/naftiko/framework/wiki/Contribute)


Please join the community of users and contributors in [this GitHub Discussion forum!](https://github.com/orgs/naftiko/discussions).

<img src="https://naftiko.github.io/docs/images/navi/navi_hello.svg" width="50">
