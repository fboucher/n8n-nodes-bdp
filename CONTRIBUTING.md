# Contributing to n8n-nodes-bdp

Thanks for your interest in `n8n-nodes-bdp`, the n8n community node for the EcoStruxure
Building Data Platform (BDP). Bug reports, documentation fixes, examples and focused code
changes are welcome.

This is a small project maintained by Schneider Electric. We review changes as time allows,
and we may decline changes that do not fit the scope of the node.

By taking part, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to Contribute

- **Report a bug** or request a feature by [opening an issue](https://github.com/SchneiderElectricBuildings/n8n-nodes-bdp/issues).
- **Improve the documentation** in the README or `docs/`.
- **Share a workflow.** Example workflows live in [`examples/`](examples/README.md).
- **Fix a bug or add an operation** through a pull request.
- **Ask a question** in the [Schneider Electric Community Developer Forum](https://community.se.com/t5/EcoStruxure-Foresight-Developer/bd-p/ecostruxure-foresight-developer-forum).

For anything larger than a small fix, open an issue first so we can agree on the approach
before you spend time on it.

## Security Issues

Do **not** report vulnerabilities in a public issue. See [SECURITY.md](SECURITY.md).

## Never Share Credentials or Customer Data

Issues, pull requests, logs and screenshots are public. Before you post:

- Remove tokens, client secrets, SAS tokens, tenant IDs and connection strings.
- Remove real building, site, device or customer names and identifiers.
- Redact exported workflow JSON. Check that it holds no credential values.

Tests and examples must use synthetic data. You do not need BDP access to run the tests.

## Development Setup

You need Node.js 24 or later and npm.

```sh
git clone https://github.com/SchneiderElectricBuildings/n8n-nodes-bdp.git
cd n8n-nodes-bdp
npm install
npm run dev
```

To run a local n8n instance with the node loaded, see [Docker Compose](docs/docker-compose.md).
For code structure and conventions, see [Development](docs/development.md).

Before you open a pull request, run:

```sh
npm run lint
npm test
```

`npm run test:docker` also installs the package in a disposable n8n container. It needs
Docker and npm registry access, and is useful for changes to packaging or credentials.

## Pull Requests

1. Fork the repository and create a branch from `main`.
2. Keep the change focused. One fix or feature per pull request.
3. Add or update tests. New behavior needs a test, and a bug fix needs a test that fails
   without it.
4. Update the documentation (`README.md` and `docs/`) when behavior changes.
5. Add an entry to [CHANGELOG.md](CHANGELOG.md) for user-visible changes.
6. Make sure `npm run lint` and `npm test` pass.
7. Open the pull request and describe what changed and why. Link the issue it addresses.

### Write operations need extra care

Write operations can change BDP data or send commands to physical equipment. They follow
a stricter process, described in [Development](docs/development.md#write-operations).
In short, every write must be on the allow-list, validate its input before any request,
avoid retrying unless the repeat is harmless, and be listed in the write allow-list test.
Pull requests that add a write operation without these will not be merged.

## License

This project is licensed under the [MIT License](LICENSE.md). By submitting a contribution,
you confirm that you have the right to submit it and that it is licensed under the same terms.
