# Mitosu Agent releases

Public downloads for signed Mitosu Agent releases. The agent's source code is maintained separately in private repositories.

The installer entry point is:

```sh
https://install.mitosu.io/agent
```

The versioned bootstrap downloads the verified manifest, platform payload,
and installation helper from the immutable release origin. Downloads require
no GitHub account or token.

Immutable asset URLs have this form:

```text
https://install.mitosu.io/releases/<VERSION>/<ASSET>
```

Each completed release includes:

- Linux arm64 and x86_64 payloads, and signed, notarized macOS packages for both architectures.
- Platform installation helpers.
- `manifest.tsv` and `bundle.ml-dsa-87.sig`, which authenticates the manifest
  and the complete rendered bootstrap together.
- `mitosuagent.spdx.json` and `provenance.json`.
- The rendered bootstrap, which pins the manifest's SHA-512.

Use the app-generated install command or verify the bundle under the approved
ML-DSA-87 public key before running the bootstrap. The bootstrap checks the
pinned manifest digest and the selected asset digests before installation.
Publication requires the ML-DSA-87 proof, and each published version is immutable.
