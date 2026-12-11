# kstrlctl

The Kestrel CLI: create Kestrel clusters (dedicated Kubernetes control planes) and point
`kubectl` at them, from your terminal.

```sh
brew install kestrel-infrastructure/tap/kstrlctl
# or
curl -fsSL https://www.kestrelinfrastructure.com/install.sh | sh

kstrlctl auth login                 # paste an API token from the console
kstrlctl cluster create my-dev      # create, wait until it serves, switch kubectl to it
```

**Docs:** https://www.kestrelinfrastructure.com/docs/cli

This repository holds kstrlctl's [releases](https://github.com/Kestrel-Infrastructure/kstrlctl/releases):
one archive per platform (macOS and Linux, amd64 and arm64), `checksums.txt`, and
`checksums.txt.sig`, an ed25519 signature of `checksums.txt` by Kestrel's release key:

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAQblZXc7bVypTXMF/hsg9ceO77+kF9pWEOi8lJorLUZ4=
-----END PUBLIC KEY-----
```

`kstrlctl update` checks that signature before it installs anything. To check a download by
hand, see [the docs](https://www.kestrelinfrastructure.com/docs/cli#or-download-it-yourself).
