# kingster-core-releases

Public release assets for `kingster-core`. Each release is tagged with the core release name (for example `reference-6`) and has two files:

- `verify-core.mjs`: the checker. It hashes every file under a repo's `core/` folder (and the `api/` entry files) and compares the result with a manifest.
- `CORE.sha256`: the manifest for that release, one SHA-256 hash and file path per line.

Run the release's own copy of the checker against a repo, so editing the repo's own checker does not help:

```
node verify-core.mjs --root <repo>/core --manifest CORE.sha256
```

It prints `verify-core ok, N files` when every file matches.

The files contain no secrets. The source repository, `kingster-core`, is private; this repository exists only so the check can download these two files without a token. There is no code here to build or run beyond the single script.
