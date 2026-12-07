# Changelog

## [0.4.0](https://github.com/LuigiDavideMicca/vue-smart-state/compare/v0.3.0...v0.4.0) (2026-12-07)


### Features

* cookieStorage takes a domain, to share a value with subdomains ([bd4443d](https://github.com/LuigiDavideMicca/vue-smart-state/commit/bd4443d0e9d58c0919d067df4962394b852144e8))
* readSmartCookie reads a persisted cookie on the server for a flash-free first render ([d5793d1](https://github.com/LuigiDavideMicca/vue-smart-state/commit/d5793d18124f93045212e959bcbef8fbade763c8))
* storageKey can be a ref or getter, and the state follows the key when it changes ([162822e](https://github.com/LuigiDavideMicca/vue-smart-state/commit/162822eb2592f19326315bff130d7f9cd881d363))


### Bug Fixes

* a key on sessionStorage and the same key on localStorage no longer share a broadcast channel ([6cc2b63](https://github.com/LuigiDavideMicca/vue-smart-state/commit/6cc2b634395c7e8de19f5dd8b210a60a94946f11))
* a migrated value is stored with the new version instead of being migrated on every load ([70d66bb](https://github.com/LuigiDavideMicca/vue-smart-state/commit/70d66bbf13a497e25f1f12d4476bc7be26d95f80))
* a new instance sees a same-tab edit still waiting for its debounced write ([c69f879](https://github.com/LuigiDavideMicca/vue-smart-state/commit/c69f879c943ed66d1181a19d9aa551132c256524))
* a value past its ttl expires in open tabs and leaves storage ([da9e433](https://github.com/LuigiDavideMicca/vue-smart-state/commit/da9e4337a7fb5dcb45c5afde81041b7606a377c1))
* a value set in the same tick as an unmount or a stopped scope is persisted ([321bbf9](https://github.com/LuigiDavideMicca/vue-smart-state/commit/321bbf92d93dac4a411e6a67e23b60d059fd9ce0))
* a value stored by a newer version is kept for that version, not passed to migrate ([f42ad44](https://github.com/LuigiDavideMicca/vue-smart-state/commit/f42ad44ce31df624583e1c4c3bde38fe61ad9922))
* a value too large for a cookie is reported instead of silently lost ([01c611a](https://github.com/LuigiDavideMicca/vue-smart-state/commit/01c611a3eba04942a154a10269ececb74d9dbfbf))
* data rejected by a schema is reported to onError, like a throwing parse ([b47b549](https://github.com/LuigiDavideMicca/vue-smart-state/commit/b47b549bf39c3ffe0fb05f62697dbec26db75684))
* instances of one key on cookieStorage() stay in sync in the same tab ([3902b30](https://github.com/LuigiDavideMicca/vue-smart-state/commit/3902b309dae8f9bd8cc416b9c46f5cda49963919))
* on sessionStorage, a value from another tab is stored in this tab too and survives a reload ([c68bbc5](https://github.com/LuigiDavideMicca/vue-smart-state/commit/c68bbc543de655552eba6824159330d1cbb1258d))
* same-tab instances syncing over BroadcastChannel no longer revert each other ([c1c96f1](https://github.com/LuigiDavideMicca/vue-smart-state/commit/c1c96f17dd9e80efcd179af8861a9cf5d65eb6e6))
* with deepWatch, an in-place edit made in the same tick as an unmount is persisted ([3f1fb95](https://github.com/LuigiDavideMicca/vue-smart-state/commit/3f1fb958b2329c572e9f805e49017621efda0e94))


### Performance Improvements

* each edit serializes the value once and each read parses it once ([325b4aa](https://github.com/LuigiDavideMicca/vue-smart-state/commit/325b4aac0486d73f8c6add9d57c95c6c9a6d9acc))
* hydrating a stored value no longer copies the initial value twice ([def9fb9](https://github.com/LuigiDavideMicca/vue-smart-state/commit/def9fb9882276270b5b6955d1b67dca2135d2316))
* one storage listener per tab finds the instances of a changed key directly ([c903915](https://github.com/LuigiDavideMicca/vue-smart-state/commit/c9039150f63b1a27456c4eb26e3e07ce3d719ad3))

## [0.3.0](https://github.com/LuigiDavideMicca/vue-smart-state/compare/v0.2.1...v0.3.0) (2026-11-11)


### ⚠ BREAKING CHANGES

* setting undefined removes the persisted entry; the initial value is copied, so the object passed in is no longer the state; instances persisting under the same storage and key in one tab now share every change; an async schema is reported to onError instead of console.error.

### Features

* same-tab instances share state, hydrate after mount, and the sync bugs fixed ([bd085c4](https://github.com/LuigiDavideMicca/vue-smart-state/commit/bd085c40877d30327a45ce36c38a6a7a3ff5e83a))


### Bug Fixes

* an edit made in the same tick as an outside value is persisted ([0c4ee5f](https://github.com/LuigiDavideMicca/vue-smart-state/commit/0c4ee5ff29d5422b68e2a74dc13a4993b8a0a0bd))
* the write guard no longer slows mutations, drops reverts or stops ttl renewals ([2cab6c6](https://github.com/LuigiDavideMicca/vue-smart-state/commit/2cab6c6661fcec3e73bcd0fd1fb9d847a526ed7d))

## [0.2.1](https://github.com/LuigiDavideMicca/vue-smart-state/compare/v0.2.0...v0.2.1) (2026-07-28)


### Bug Fixes

* **ci:** upgrade npm for the oidc token exchange ([9c2c6a7](https://github.com/LuigiDavideMicca/vue-smart-state/commit/9c2c6a7987e2b8838443d8fec4e0a366a4199add))

## [0.2.0](https://github.com/LuigiDavideMicca/vue-smart-state/compare/vue-smart-state-v0.1.0...vue-smart-state-v0.2.0) (2026-07-28)


### Features

* broadcastchannel cross-tab sync with storage-event fallback ([4ea1c76](https://github.com/LuigiDavideMicca/vue-smart-state/commit/4ea1c767b1289f3b2857a50dca9acca2d49c0db1))
* mergeDefaults for stored plain objects ([1f970d0](https://github.com/LuigiDavideMicca/vue-smart-state/commit/1f970d0ca57c6d8b148786c5efbaa9abb613a5bd))
* pluggable storage backend and ssr-safe cookieStorage ([7c95650](https://github.com/LuigiDavideMicca/vue-smart-state/commit/7c956503765332515849e70cb2a78e839f0ffd71))
* standard schema validation for hydrated and synced values ([6e54048](https://github.com/LuigiDavideMicca/vue-smart-state/commit/6e540489194fc0ee851a8fb47ae146dd539d852b))
* versioned envelopes with migrate and runtime parse validation ([4aaaf3f](https://github.com/LuigiDavideMicca/vue-smart-state/commit/4aaaf3f6372a851eb97cecb82ca61f1793707494))
