# paveg/homebrew-tap

Homebrew tap for paveg's tools. Release workflows publish to it; do not edit the generated files by hand.

```sh
brew install paveg/tap/abx
```

## How casks get here

No release repository holds a token for this tap. A release attaches its cask, signed with
[build provenance](https://docs.github.com/actions/security-for-github-actions/using-artifact-attestations),
and `.github/workflows/sync.yml` pulls it every hour with this repository's own token after
`gh attestation verify` checks that the release workflow of that tag built it. Run the workflow by
hand to pick up a release sooner.
