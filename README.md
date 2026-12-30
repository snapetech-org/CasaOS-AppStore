# ZimaOS AppStore Source

[Browse apps](Apps/) · [Contribute](CONTRIBUTING.md) · [Build a store](docs/guides/third-party-store-guide.md) · [Workflows](docs/guides/official-actions-and-workflows.md)

This fork contains the app definitions used by the ZimaOS store project. Review the Compose file, image source, persistent storage and screenshots for one app before proposing a listing. Store publication and review happen separately from edits in this checkout.

[![GitHub issues by-label](https://img.shields.io/github/issues/IceWhaleTech/CasaOS-AppStore/help%20wanted?label=help%20wanted&style=for-the-badge)](https://github.com/IceWhaleTech/CasaOS-AppStore/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) [![GitHub contributors](https://img.shields.io/github/contributors/IceWhaleTech/CasaOS-AppStore?style=for-the-badge)](https://github.com/IceWhaleTech/CasaOS-AppStore/graphs/contributors)



For third-party store maintainers who want to reuse the official build and publish approach, start with [Official Actions and Workflows](./docs/guides/official-actions-and-workflows.md).

## Documentation

- [Contributing Guide](./CONTRIBUTING.md)
- [Third-party Store Guide](./docs/guides/third-party-store-guide.md)
- [Official Actions and Workflows](./docs/guides/official-actions-and-workflows.md)

## Third-party Store List

- [Awesome Store list](https://awesome.casaos.io/content/3rd-party-app-stores/list.html)

## Contributors

<a href="https://github.com/IceWhaleTech/CasaOS-AppStore/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=IceWhaleTech/CasaOS-AppStore" />
</a>

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. Manually dispatched GitHub Actions workflows run these scans only on private ephemeral JIT runners; CodeQL is allowed. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
