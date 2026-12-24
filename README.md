# situationapi

This repository has been split up. Each data source now has its own Rust client in its own repository, so you can install, pin and follow only the one you use.

| Source | Repository | Old crate here |
| --- | --- | --- |
| Any RSS or Atom feed | [feed-client-rs](https://github.com/davidawad/feed-client-rs) | `situationapi-feeds` |
| GDELT DOC 2.0 | [gdelt-rs](https://github.com/davidawad/gdelt-rs) | `situationapi-gdelt-doc` |
| mempool.space (Bitcoin) | [mempool-rs](https://github.com/davidawad/mempool-rs) | `situationapi-mempool` |
| PublicNode (Ethereum) | [publicnode-rs](https://github.com/davidawad/publicnode-rs) | `situationapi-mempool` |
| IMF PortWatch | [portwatch-rs](https://github.com/davidawad/portwatch-rs) | `situationapi-portwatch` |
| UCDP conflict data | [ucdp-rs](https://github.com/davidawad/ucdp-rs) | `situationapi-ucdp` |
| USAspending.gov | [usaspending-rs](https://github.com/davidawad/usaspending-rs) | `situationapi-usaspending` |
| WARN Act layoff notices | [warn-rs](https://github.com/davidawad/warn-rs) | `situationapi-warn` |

## Moving over

Change the dependency and the crate name:

```toml
# before
situationapi-warn = { git = "https://github.com/davidawad/situationapi", package = "situationapi-warn" }

# after
warn = { git = "https://github.com/davidawad/warn-rs", tag = "v0.1.0" }
```

Then replace `situationapi_warn::` with `warn::` in your code. Four clients changed more than their name:

- `ucdp`: `fetch` takes a start date and reads every monthly Candidate release, not one fixed release.
- `gdelt`: one client for article lists and timelines; it tries a request four times by default (`with_max_attempts` changes that).
- `publicnode`: `scan_ethereum` takes the ETH/USD price as an argument. Nothing calls Coinbase any more.
- `usaspending-rs`: a different, async client that covers the whole API. The old crate sends no User-Agent and USAspending answers it with HTTP 403.

The code here still builds and existing git dependencies on it keep working, but it is archived and gets no further fixes.

GPL-3.0-or-later; see [LICENSE](LICENSE). These are unofficial clients, not affiliated with any of the providers above.
