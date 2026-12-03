# n8n-nodes-bdp

The official Schneider Electric EcoStruxure **Building Data Platform (BDP)** community node for n8n. Use it to read building data, query BDP with GraphQL, and send selected updates and telemetry from your workflows.

> **Before using write operations:** they can change BDP data or send commands to physical equipment, and cannot be undone. Test with designated test data or equipment first. **Set On Demand** and **Run On Demand** send commands directly to source systems.

[n8n](https://n8n.io/) is a workflow automation platform.

## Installation

Follow the [n8n community nodes installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) and install `@schneiderelectricbuildings/n8n-nodes-bdp`.

To try the node locally without installing the npm package, use the [Docker Compose setup](docs/docker-compose.md).

## What you can do

| Resource                       | Available operations                                           |
| ------------------------------ | -------------------------------------------------------------- |
| Organization, Site             | Get Many, Get                                                  |
| Building, Floor, Space, Device | Get Many, Get, Historical Values                               |
| Measurement Point              | Get Many, Get, Historical Values, Update                       |
| Device Group                   | Get Many, Get, Historical Values, Get On Demand, Set On Demand |
| Source                         | Get Many, Get, Run On Demand                                   |
| Dataset                        | Get Many, Get, Create, Update, Delete                          |
| Event Hub                      | Get Many, Get, Update                                          |
| Telemetry                      | Send                                                           |
| GraphQL                        | Execute Query (read-only)                                      |

Most operations only read data. The specific write operations are listed in the [REST operations guide](docs/operations.md#write-operations); GraphQL queries are read-only. See the guides for operation details, inputs, and behavior.

## Credentials

REST and GraphQL operations use a **BDP Community OAuth2 API** credential. Telemetry **Send** uses a separate **BDP Telemetry Ingress API** credential. Ask your BDP administrator for the required access details, then follow the [credential setup guide](docs/credentials.md).

## Try an example

Import an [example workflow](examples/README.md) to list buildings, floors, and spaces, or read building and measurement-point history. Choose the **local** or **npm** examples to match how you installed the node. Follow each workflow's sticky notes to configure it.

## Compatibility

- Tested with self-hosted n8n **2.44.4**. n8n Cloud eligibility is not yet confirmed.
- Runtime: Node.js 22 or later. Development and build tooling requires Node.js 24 or later.

## Documentation

- [Credentials](docs/credentials.md)
- [REST operations and write-operation safety](docs/operations.md)
- [GraphQL Execute Query](docs/graphql.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Local Docker Compose setup](docs/docker-compose.md)
- [Development](docs/development.md)
- [Acceptance status](docs/acceptance-status.md)

## Resources

- [n8n community nodes documentation](https://docs.n8n.io/integrations/#community-nodes)
- BDP API references: [REST](https://exchange.se.com/devportal/?api=bdp-api-spec-v3-bundle&id=122362), [GraphQL](https://exchange.se.com/devportal/?api=bdp-graphql-api-spec-v1&id=122362), and [Telemetry Ingress](https://exchange.se.com/devportal/?api=bdp-ingress-api-spec-v1-bundle&id=894350)
- [Report an issue](https://github.com/SchneiderElectricBuildings/n8n-nodes-bdp/issues)
- [Schneider Electric Community Developer Forum](https://community.se.com/t5/EcoStruxure-Foresight-Developer/bd-p/ecostruxure-foresight-developer-forum)

## License

[MIT](LICENSE.md)
