# graphql-shield

## 7.6.6

### Patch Changes

- [`4fda6e4`](https://github.com/maticzav/graphql-shield/commit/4fda6e4f95c12b85404712342fc09c4cef03a6bb) Thanks [@raheelriax](https://github.com/raheelriax)! - Add a changeset for the `util.isUndefined` removal fixed in #1552 (76dd222). That fix landed on `master` without a changeset, so it's never been released — `graphql-shield` crashes on runtimes where the deprecated `util.isUndefined` has been removed, since it's still called in `RuleChain`/`RuleRace` iteration. This changeset lets the existing release workflow cut a patch release containing the fix, published under this fork's scope (`@cdmbase/graphql-shield`) since we don't own the unscoped `graphql-shield` name on npm.

## 7.6.5

### Patch Changes

- [#1493](https://github.com/dimatill/graphql-shield/pull/1493) [`00d3c47`](https://github.com/dimatill/graphql-shield/commit/00d3c4764900e8835ae7c586ebe6a2e7f25fd688) Thanks [@dimatill](https://github.com/dimatill)! - ESM build fix

## 7.6.4

### Patch Changes

- [#1470](https://github.com/dimatill/graphql-shield/pull/1470) [`ddf293e`](https://github.com/dimatill/graphql-shield/commit/ddf293e2554e31bf0de8eee00d07bdf58e4f8a8b) Thanks [@mhassan1](https://github.com/mhassan1)! - fix(deps): add missing `tslib` dependency

## 7.6.3

### Patch Changes

- [#1461](https://github.com/dimatill/graphql-shield/pull/1461) [`9b35bb7`](https://github.com/dimatill/graphql-shield/commit/9b35bb7184f8da7111c8524f01a33411e4693b79) Thanks [@dimatill](https://github.com/dimatill)! - fix wildcard rules are not reusable

## 7.6.1

### Patch Changes

- 0da0a61: fix corrupted release

## 7.6.0

### Minor Changes

- 32b91fe: Bump Package Dependencies
