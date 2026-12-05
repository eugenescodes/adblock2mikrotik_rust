# adblock2mikrotik_rust

Convert ad-blocking filter lists to MikroTik RouterOS DNS adlist format.

> [!NOTE]
> This is a Rust rewrite of
> [adblock2mikrotik](https://github.com/eugenescodes/adblock2mikrotik)

> [!TIP]
> Ready-to-use URL for RouterOS:

```text
https://eugenescodes.github.io/adblock2mikrotik_rust/hosts.txt
```

GitHub Actions regenerates the list and deploys the site every four hours. The
same workflow runs when the landing-page template changes. The generated file
is not committed to `main`. To trigger a deployment manually, run
**Update hosts** from the Actions tab.

## Overview

Transforms popular ad-blocking filter lists (Hagezi) into a compact format
compatible with the MikroTik RouterOS 7.15+ DNS adlist feature. Optimized for
memory-constrained low-resource devices like the
[RB951Ui-2nD hAP](https://mikrotik.com/product/RB951Ui-2nD) (which has 16 MB
storage).

### Sources

| List | Description |
| --- | --- |
| [Hagezi Multi PRO mini](https://github.com/hagezi/dns-blocklists?tab=readme-ov-file#ledger-multi-pro-mini-recommended-for-browsermobile-adblockers-) | General ad/tracker blocking |
| [Hagezi TIF mini](https://github.com/hagezi/dns-blocklists?tab=readme-ov-file#closed_lock_with_key-threat-intelligence-feeds---mini-version-) | Threat intelligence feeds |
<!--
| [Hagezi Gambling mini](https://github.com/hagezi/dns-blocklists?tab=readme-ov-file#slot_machine-gambling---mini-version-) | Gambling sites |
-->

## Features

- Converts `||example.com^` rules to MikroTik DNS adlist format
  (`0.0.0.0 example.com`)
- Deduplicates entries across all sources, in the order the sources are
  configured
- Validates domains against RFC rules (rejects double-dots,
  leading/trailing hyphens, over-long labels/TLDs)
- Normalizes domains to lowercase
- Extracts and validates domains while streaming each download, so raw rule
  text is not kept in memory
- Fetches sources in parallel, capped at 3 concurrent requests, with up to
  3 attempts total (2 retries) and exponential backoff
- Bounded connection and body-read timeouts (3s to connect, 10s per read)
- Writes `hosts.txt` atomically — a failed or interrupted run never leaves
  a partial file in place
- Exits non-zero, writing nothing, if any configured source can't be
  fetched or if the result would be empty — a narrow or stale list is
  never published
- Command-line interface with `--config`, `--output`, `--dry-run` and
  `--quiet`
- Compatible with RouterOS 7.15+

### How the published list is updated

The `Update hosts` workflow regenerates `hosts.txt`, combines it with
[pages/index.html](pages/index.html), and deploys both to GitHub Pages every
four hours. Editing the page template on `main` also runs the workflow and
regenerates the list. Deployments happen even if the list has not changed. The
generated file is not committed to `main`; if generation or publication fails,
the previous Pages deployment stays in place.

GitHub Pages must be enabled for this repository with **Settings → Pages →
Build and deployment → Source: GitHub Actions**. To trigger an update manually,
run **Update hosts** from the Actions tab; publication follows automatically if
the list changed.

## Usage

### Option 1 — Cargo (recommended)

```bash
# Install Rust if not already installed
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# Clone and run
git clone https://github.com/eugenescodes/adblock2mikrotik_rust
cd adblock2mikrotik_rust
cargo run --release
```

After running, `hosts.txt` is created in the current directory.

`cargo run` builds the project and runs the converter. For repeated use, build
once with `cargo build --release` and run
`./target/release/adblock2mikrotik_rust`.

### Command-line options

```text
adblock2mikrotik_rust [-h] [-V] [-c FILE] [-o FILE] [-n] [-q]
```

| Option | Description |
| --- | --- |
| `-h`, `--help` | Show help and exit |
| `-V`, `--version` | Show the version and exit |
| `-c FILE`, `--config FILE` | Read sources from this TOML file. The file must exist — unlike `./config.toml`, a missing `--config` file is an error, not a reason to use the defaults |
| `-o FILE`, `--output FILE` | Write the hosts file here (the directory must exist) |
| `-n`, `--dry-run` | Do everything — fetch, validate, deduplicate, report the counts — but don't write the hosts file. The exit status is the same as for a real run |
| `-q`, `--quiet` | Only print warnings and errors |

Defaults without options: sources from `./config.toml` if it exists, otherwise
the [bundled default sources](#configuration); output to `$OUTPUT_DIR/hosts.txt`
if `OUTPUT_DIR` is set (as in the Docker image), otherwise `./hosts.txt`.
Command-line options take precedence over both.

Examples:

```bash
cargo run --release -- --config my-lists.toml --output /tmp/blocklist.txt
cargo run --release -- --dry-run -c new.toml # check a new config
cargo run --release -- -q # quiet, e.g. for cron
docker run --rm adblock2mikrotik_rust --help # options work with Docker too
```

The exit status is `0` on success, `1` if the configuration is unusable, any
source could not be fetched, no supported domains were found, or the output
could not be written. On failure, the existing output file is left untouched.
Invalid command-line arguments return `2`. This makes it easy to use in
scripts, for example to switch to a new config only if it works:

```bash
cargo run --release -- --dry-run -c new.toml && mv new.toml config.toml
```

### Option 2 — Docker

```bash
docker build -t adblock2mikrotik_rust .
```

```bash
# Linux / macOS
docker run --rm --user $(id -u):$(id -g) -v "$(pwd)":/output adblock2mikrotik_rust

# Windows (PowerShell)
docker run --rm -v "${PWD}:/output" adblock2mikrotik_rust
```

> [!NOTE]
> The `-v` flag mounts your current directory into the container at `/output`.
> The binary writes `hosts.txt` to `/output`, so the file appears directly
> in your current directory on the host — no manual copying needed.
>
> On Linux, the container runs as its own non-root user, which cannot write to
> your bind-mounted directory unless the UIDs match. `--user $(id -u):$(id -g)`
> makes the binary run as *you*, so `hosts.txt` gets write access and is owned
> by your current user. Not required on macOS or Windows (Docker Desktop handles
> this automatically).
>
> On SELinux systems (Fedora, RHEL, CentOS), add the `:Z` suffix to the volume
> so the bind mount is relabeled for the container: `-v "$(pwd)":/output:Z`.

After running either option, `hosts.txt` is created in the current directory.

## MikroTik RouterOS Integration

### Add adlist via URL

```routeros
/ip/dns/adlist add \
    url=https://eugenescodes.github.io/adblock2mikrotik_rust/hosts.txt \
    ssl-verify=no
```

### Optional: enable SSL verification

If you want to use `ssl-verify=yes`, you can download and import
[CA certificates](https://curl.se/docs/caextract.html) using the following
commands:

```routeros
/tool fetch url=https://curl.se/ca/cacert.pem

/certificate import file-name=cacert.pem passphrase=""

/ip/dns/adlist add \
    url=https://eugenescodes.github.io/adblock2mikrotik_rust/hosts.txt \
    ssl-verify=yes
```

### Add adlist from local file

```routeros
/ip/dns/adlist add file=hosts.txt
```

See also the official MikroTik documentation:

- [DNS Adlist - MikroTik Documentation](https://help.mikrotik.com/docs/spaces/ROS/pages/37748767/DNS#DNS-Adlist)
- [Certificates - MikroTik Documentation](https://help.mikrotik.com/docs/spaces/ROS/pages/2555969/Certificates)

## Configuration

By default, the converter uses two pre-configured Hagezi filter lists (see
[Sources](#sources) above). These defaults live in `config.toml.example` — the
same file you copy to customize your own sources — and are embedded into the
binary at compile time (`include_str!`), so they work regardless of where the
binary runs, with no extra file needed alongside it. You can override them by
creating a `config.toml` file:

### Customize sources

- Copy the example configuration:

```bash
cp config.toml.example config.toml
```

- Edit `config.toml` to add or remove sources:

```toml
[sources]
urls = [
    "https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/pro.mini.txt",
    "https://cdn.jsdelivr.net/gh/hagezi/dns-blocklists@latest/adblock/tif.mini.txt",
]
```

- Run the converter:

```bash
cargo run --release
```

The converter loads sources from `config.toml` in the current working directory.
If that file does not exist, it falls back to the built-in defaults (the
embedded `config.toml.example`). If `config.toml` exists but has no usable
`[sources] urls` — malformed TOML, a value that isn't a list of URL strings, or
an empty list — the script reports an error and exits with a non-zero status
without writing `hosts.txt`: a typo in your own config is never silently
replaced by the defaults.

#### Using a custom `config.toml` with Docker

The image only bundles the compiled binary — `config.toml.example` isn't copied
in, and neither is your own `config.toml`. The binary looks for `config.toml` in
its working directory, which is `/app` inside the container (see `WORKDIR /app`
in the Dockerfile). Mount your file there:

```bash
docker run --rm --user $(id -u):$(id -g) \
  -v "$(pwd)":/output \
  -v "$(pwd)/config.toml":/app/config.toml:ro \
  adblock2mikrotik_rust
```

### Finding additional filter lists

The converter supports domain rules in AdBlock format, such as `||domain.com^`.
Other rule types — including exception rules (`@@||…`), cosmetic filters
(`##`), regular expressions, and wildcards — are skipped. A source with no
supported domain rules fails the run rather than publishing an empty or partial
list.

For more Hagezi lists, visit the
[Hagezi DNS blocklists repository](https://github.com/hagezi/dns-blocklists).

## Development

This project uses [Cargo](https://doc.rust-lang.org/cargo/) for dependency
management, [Clippy](https://github.com/rust-lang/rust-clippy) for linting,
[rustfmt](https://github.com/rust-lang/rustfmt) for formatting, and
[zizmor](https://docs.zizmor.sh/) to audit GitHub Actions workflows. The Rust
toolchain channel is set to `stable` in `rust-toolchain.toml`; the minimum Rust
version is specified by `rust-version` in `Cargo.toml`.

### Project structure

```text
.
├── src/
│   ├── main.rs             # CLI, configuration loading, and exit codes
│   └── lib.rs              # fetching, parsing, deduplication, and output
├── tests/                  # integration tests
├── config.toml.example     # embedded default source URLs
├── pages/index.html        # GitHub Pages landing page
├── Cargo.toml              # package metadata and dependencies
└── .github/workflows/      # CI and scheduled Pages publishing
```

### Prerequisites

Install Rust via [rustup](https://rustup.rs/):

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### Run checks

```bash
# check formatting
cargo fmt --all --check

# lint all targets and features
cargo clippy --locked --all-targets --all-features -- -D warnings

# run tests
cargo test --locked --verbose

# run documentation tests
cargo test --locked --doc
```

To apply formatting locally, run:

```bash
cargo fmt --all
```

### GitHub Actions workflows

| Workflow | Runs on | What it does |
| --- | --- | --- |
| [CI](.github/workflows/ci.yml) | Pushes to `main`, pull requests targeting `main`, manual | Checks Markdown and Rust formatting, audits GitHub Actions with zizmor, runs Clippy and tests, and builds the Docker image |
| [Update hosts](.github/workflows/update-hosts.yml) | Every four hours, manual, or when `pages/index.html` changes on `main` | Generates `hosts.txt`, prepares the site, deploys it, and verifies both published files |

On pushes and pull requests, CI checks formatting, audits the workflows, runs
tests, and builds the Docker image. It does not auto-commit formatting fixes or
publish a Docker image.

## Contributing

1. Open a
   [GitHub issue](https://github.com/eugenescodes/adblock2mikrotik_rust/issues)
   to discuss major changes before starting work.
2. Fork the repo and create a feature branch:
   `git checkout -b feature/your-feature`
3. Make your changes and run the checks in [Development](#development).
4. Commit with a clear message and push to your fork.
5. Open a Pull Request targeting `main` with a description of what and why.
6. CI runs on the pull request and reports any checks that need attention.

## License

[GNU GPL v3.0](LICENSE)

## Acknowledgments

- [Hagezi](https://github.com/hagezi/dns-blocklists) for maintaining
  comprehensive filter lists
- MikroTik for the DNS adlist feature in RouterOS 7.15+

---

> This tool is not affiliated with MikroTik.
