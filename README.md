# Certgen: free Let's Encrypt SSL certificates from your terminal

[![CI](https://github.com/cdrrazan/certgen/actions/workflows/ci.yml/badge.svg)](https://github.com/cdrrazan/certgen/actions/workflows/ci.yml)
![Ruby](https://img.shields.io/badge/Ruby-3.3%2B-red)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**Certgen** is a pure Ruby CLI tool that generates free SSL certificates from [Let's Encrypt](https://letsencrypt.org) using **DNS-01 verification**. It's built for developers and site owners on cPanel or manually managed servers, who need certificate files they can upload themselves.

## Contents

- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Setup](#-setup)
- [Usage](#-usage)
- [DNS setup](#%EF%B8%8F-dns-setup)
- [How it works](#-how-it-works)
- [Development](#-development)
- [Project structure](#-project-structure)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

## ✨ Features

| | |
|---|---|
| 🔐 **DNS-01 verification** | No web server, open ports or firewall changes needed. You only add a TXT record. |
| 🌐 **Apex + www in one cert** | `example.com` and `www.example.com` are always covered together. |
| 🧪 **Staging mode** | `certgen test` runs the whole flow against Let's Encrypt staging, so you don't burn production rate limits. |
| ♻️ **Reusable account key** | Your ACME account key is created once and reused for every renewal. |
| 📦 **Upload-ready output** | Certificate, private key, CA bundle and a ZIP of all three, ready for cPanel or any hosting panel. |
| 🧩 **Usable from Ruby** | Call `Certgen.generate` from your own scripts. |

## 🧰 Tech stack

| Component | Version |
|---|---|
| Ruby | 3.3+ |
| [acme-client](https://github.com/unixcharles/acme-client) (RFC 8555 / ACME v2) | 2.0.21 |
| [rubyzip](https://github.com/rubyzip/rubyzip) | 2.4.1 |
| faraday-net_http · faraday-retry | 3.4.0 · 2.3.1 |
| RSpec · RuboCop | 3.13 · 1.75 |

## 📦 Setup

**Requirements:** Ruby 3.3 or newer, Bundler, and access to your domain's DNS so you can create TXT records.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/cdrrazan/certgen
   cd certgen
   ```

2. **Install dependencies:**
   ```bash
   bin/setup
   ```
   This installs Bundler if it's missing, then runs `bundle install`.

### 🌍 Global usage (recommended)

To run `certgen` from anywhere without typing the full path, symlink it into your system bin:

```bash
sudo ln -s "$(pwd)/bin/certgen" /usr/local/bin/certgen
```

Now you can run:

```bash
certgen generate --domain example.com --email user@example.com
```

## 🚀 Usage

```text
Usage: certgen [command] [options]

Available Commands:
    generate     Issue a production SSL certificate (subject to rate limits)
    test         Use Let's Encrypt Staging for validation/testing

Global Options:
    -d, --domain DOMAIN              The target domain (e.g., 'example.com'). Includes 'www' automatically.
    -e, --email EMAIL                Contact email for ACME account registration.
    -v, --version                    Display version information.
    -h, --help                       Show this help message.
```

### 🔧 Generating a certificate

From the project directory:

```bash
bin/certgen generate --domain example.com --email user@example.com
```

This command will:

1. Generate or reuse your Let's Encrypt account key
2. Print the DNS-01 TXT records you need to create
3. Wait for you to press Enter once the DNS records are live
4. Generate the certificate files
5. Zip them for upload to cPanel or any hosting service

### 🧪 Testing with Let's Encrypt staging

To avoid hitting rate limits while you're testing, use the staging environment:

```bash
certgen test --domain example.com --email you@example.com
```

- It runs the same process against the staging ACME server.
- Useful for checking your DNS setup without issuing real (browser-trusted) certificates.

### 🧩 Using it from Ruby

```ruby
require_relative 'path/to/certgen/lib/certgen'

Certgen.generate(domain: 'example.com', email: 'user@example.com')
```

This issues a production certificate and still prompts on the terminal for the DNS step. Failures raise `Certgen::Error`.

### 🔄 Output files

Certificates are saved in:

```
~/.ssl_output/example.com/
├── certificate.crt    # full chain: your certificate + intermediate
├── private_key.pem    # the certificate's private key (keep it secret)
├── ca_bundle.pem      # chain copy for panels that ask for a CA bundle
└── cert_bundle.zip    # all three files, zipped
```

Each run **replaces** that folder, so copy out anything you want to keep first. Your ACME account key lives at `~/.certgen/acme_account.key`; keep it safe for future renewals.

### 🐞 Debugging

Unexpected errors print a short message. Set `DEBUG` to see the full backtrace:

```bash
DEBUG=1 bin/certgen test --domain example.com --email you@example.com
```

## ✍️ DNS setup

For each domain (the apex and `www`), you'll be asked to create a TXT record:

```text
Type:  TXT
Host:  _acme-challenge.example.com
Value: abc123...
```

Use [dnschecker.org](https://dnschecker.org) to confirm the record has propagated before you press Enter. Let's Encrypt checks it as soon as you continue.

## 🧭 How it works

```mermaid
flowchart TD
    A["bin/certgen"] --> B["Certgen::CLI<br/>parse command + flags"]
    B -->|generate / test| C["Certgen::Generator#run"]
    C --> D["Load or create ACME account key<br/>~/.certgen/acme_account.key"]
    D --> E["Register account with Let's Encrypt<br/>(production or staging)"]
    E --> F["New order for apex + www"]
    F --> G["Print TXT record, wait for Enter"]
    G --> H["Request validation, poll until valid"]
    H --> I["New RSA 4096 key + CSR, finalize order"]
    I --> J["Write .crt / .pem / bundle + ZIP<br/>~/.ssl_output/&lt;domain&gt;/"]
```

## 🛠 Development

```bash
bin/setup              # install dependencies
bundle exec rspec      # run the test suite
bundle exec rubocop    # lint
bundle exec rubocop -a # safe autocorrect
```

The specs mock the ACME API and the file system, so they're fast and never contact Let's Encrypt. CI runs RuboCop and RSpec (Ruby 3.3 and 3.4) on every push and pull request.

## 🗂 Project structure

```
certgen/
├── bin/
│   ├── certgen              # CLI executable
│   └── setup                # dependency bootstrap
├── lib/
│   ├── certgen.rb           # namespace, VERSION, Certgen.generate
│   └── certgen/
│       ├── cli.rb           # OptionParser commands and flags
│       └── generator.rb     # ACME flow: account, order, DNS-01, CSR, files
└── spec/                    # RSpec suite with ACME mocks
```

## 🙌 Contributing

Contributions and issues are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for setup, branch naming and commit style, and follow the [Code of Conduct](CODE_OF_CONDUCT.md). Security issues go through [SECURITY.md](SECURITY.md).

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## ✍️ Author

**Rajan Bhattarai**
[GitHub](https://github.com/cdrrazan) • [Email](mailto:github@rajan.dev)
