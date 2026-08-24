---
'@reboxjs/graphql-shield': patch
---

Add a changeset for the `util.isUndefined` removal fixed in #1552 (76dd222). That fix landed on `master` without a changeset, so it's never been released — `graphql-shield` crashes on runtimes where the deprecated `util.isUndefined` has been removed, since it's still called in `RuleChain`/`RuleRace` iteration. This changeset lets the existing release workflow cut a patch release containing the fix, published under this fork's scope (`@reboxjs/graphql-shield`) since we don't own the unscoped `graphql-shield` name on npm.
