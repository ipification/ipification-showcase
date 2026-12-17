# Documentation

- [Integration guide](integration/README.md)
- [Run the showcase](integration/running.md)
- [Android Play Integrity integration](PLAY_INTEGRITY.md)

Generate the searchable HTML API reference with `npm run docs:build` and open `docs/generated/reference/index.html`. [Reference overview](reference/README.md)

The documentation build applies a temporary TypeDoc 0.28.20 compatibility patch for minimatch 11. Remove the patch, TypeDoc pin, and minimatch override when a TypeDoc release supports a patched minimatch version. See [TypeDoc PR #3169](https://github.com/TypeStrong/typedoc/pull/3169).
