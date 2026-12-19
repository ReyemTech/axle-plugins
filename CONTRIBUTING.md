# Contributing

This marketplace lists third-party agent plugins at reviewed, immutable Git commits. A listing is a recommendation to install executable instructions and related plugin code, so every addition and pin update needs maintainer review.

## Review bar

Before adding a plugin or changing its pin, reviewers must:

- Read the plugin's instructions, hooks, scripts, and install or update behavior at the proposed commit.
- Check that the listed contents summary accurately describes what the plugin provides and does.
- Confirm the repository and proposed commit belong to the intended upstream project and that the ref is immutable (a full commit SHA, not a branch or movable tag).
- Review the complete diff from the previously pinned commit, including vendored or generated files that affect installation or runtime behavior.
- Record the upstream release or commit reviewed and any material limitations in the pull request.

## Licence check

Confirm the upstream repository has a licence file at the proposed commit, read its terms, and verify that redistribution and use through this marketplace are compatible. Note the licence identifier and link to the source licence in the pull request. Do not list a plugin with missing, unclear, or incompatible licence terms until maintainers resolve the issue.

## Pin bump process

1. Open a pull request with the upstream repository, target release, full commit SHA, and the source release/commit URL.
2. Review the full diff from the current pin, rerun the review bar and licence check, and update the contents summary if needed.
3. Change only the plugin's `source.ref` and any justified metadata. Keep `ref` pinned to a full commit SHA.
4. Merge after maintainer approval. Do not use branches, version ranges, or floating tags as marketplace pins.
