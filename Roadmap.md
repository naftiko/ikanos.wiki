## Version 1.0 - Pre-Release - March 3rd, 2026 :chestnut:

The goal of this version is to start building in the open and collect early feedback to shape version 1 alpha, mostly from friends & family.
           
### Rightsize AI context
- [x] Declarative applied capability exposing MCP              
  - [x] Declarative applied capabilities with reused source capabilities

### Elevate existing APIs
- [x] Pass thru source capability
  - [x] One source HTTP adapter per capability
  - [x] Multiple source HTTP adapters per capability
- [x] Declarative source HTTP adapter and target API adapter
  - [x] Focus on source APIs with JSON payloads
  - [x] Change HTTP methods to expose proper semantics
    - E.g. Adapt read-only POST queries into cacheable GET queries
  - [x] Convert XML, Avro, CSV payloads to JSON
                
### Rightsize sets of microservices
- [x] Declarative source HTTP adapter and target API adapter
  - [x] Finish support for source APIs with JSON payloads
    - [x] Convert YAML, Protobuf, payloads to JSON
    - [x] Support sequence of steps with calls

### Capability-first approach
- [x] Declarative target API contract with mocking mode
  - [x] Allow API server adapter with no source HTTP adapter
  - [x] Reuse "const" values of output parameters as sample

### Core developer experience
- [x] Publish Java code base (Apache 2 license)
- [x] Provide Maven build and publish artifacts in GitHub Packages
- [x] Provide Docker file and publish image in GitHub Packages
- [x] Provide CLI and support help
- [x] Publish Naftiko JSON Schema
- [ ] Publish Wiki (installation, tutorial, specification, etc.)

## Version 1.0 - First Alpha - March 30th, 2026 :seedling:

The goal of this version is to deliver a MVP to enable common AI integration use cases and grow our community.
                
### Rightsize AI context
- [ ] Declarative applied capability exposing Agent Skills
- [ ] Declarative MCP exposing Resources and Prompts
     
### Enable API reuse
- [ ] Reusable source HTTP adapter declaration across capabilities
  - [ ] Declarative applied capabilities with reused source capabilities
- [ ] Support for lookups as part of API call steps
- [ ] Authenticate API and MCP Server consumers and manage permissions

### Core developer experience
- [ ] Provide per-capability Control API and MCP adapters, aligned with CLI
- [ ] Provide GitHub Action template based on [Super Linter](https://github.com/super-linter/super-linter)
- [ ] Publish Maven Artifacts to [Maven Central](https://central.sonatype.com/)
- [ ] Publish Javadocs to [Javadoc.io](https://javadoc.io)
- [ ] Publish Docker Image to [Docker Hub](https://hub.docker.com/)
- [ ] Publish JSON Schema to [JSON Schema Store](https://www.schemastore.org/)
- [ ] Publish Naftiko JSON Structure

## Version 1.0 - Second Alpha - April 27th :deciduous_tree:

The goal of this version is to deliver a MVP to enable common AI integration use cases and grow our community.

- [ ] Enable agent orchestration use cases
  - [ ] Declarative applied capability exposing A2A
- [ ] Provide enterprise grade security
  - [] Consider integration with Keycloak
- [ ] Provide Control webapp (per Capability)
- [ ] Publish Docker Desktop Extension to Docker Hub
- [ ] Fabric discovery of published capabilities for consumers

## Version 1.0 - First Beta - June :blossom:

The goal of this version is to deliver a stable MVP, including a stable Naftiko Specification

- [ ] Incorporate community feedback
- [ ] Solidify the existing alpha version scope
- [ ] Increase test coverage and overall quality

## Version 1.0 - General Availability - September :apple:

The goal of this version is to release our first version ready for production.

- [ ] Incorporate community feedback
- [ ] Solidify the existing beta version scope
- [ ] Increase test coverage and overall quality
