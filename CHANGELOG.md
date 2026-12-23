# Changelog

All notable changes to this project will be documented in this file.

## [0.2.1](https://github.com/jeroenzwart/claude-gearbox/releases/tag/v0.2.1) (2026-12-23)

### Bug Fixes

- **ask:** skip judging when nobody can answer ([8a12013](https://github.com/jeroenzwart/claude-gearbox/commit/8a120139b2cf817cd19c111f7926cb911c9a7d36))
- **model:** request another tier by its alias ([bc009d1](https://github.com/jeroenzwart/claude-gearbox/commit/bc009d118ff4708c88996ecce93609701b934e7e))

### Documentation

- record what the live tests confirmed ([be7bac1](https://github.com/jeroenzwart/claude-gearbox/commit/be7bac149eb317c8a192a0941da2072ad350b3d1))
- **development:** let ShipMark pick the release version ([123ccef](https://github.com/jeroenzwart/claude-gearbox/commit/123ccef48b360aab1cfe27b7ffae6e7f7f298f37))

### Continuous Integration

- run the checks on Claude Code 2.1.357 ([30b6117](https://github.com/jeroenzwart/claude-gearbox/commit/30b61177f636f374d443687552349ffb5b1b0821))
## [0.2.0](https://github.com/jeroenzwart/claude-gearbox/releases/tag/v0.2.0) (2026-12-23)

### Features

- **policy:** offer one level back to the session's own effort ([388b605](https://github.com/jeroenzwart/claude-gearbox/commit/388b60563736e8fff0f07729db597e892feba292))

### Bug Fixes

- **ask:** stop counting an unanswered question as a decline ([f001815](https://github.com/jeroenzwart/claude-gearbox/commit/f001815dfd7626e97268f8f77acfab3dcc983634))

### Documentation

- **development:** correct the prompt flow, reset and push steps ([301a8a3](https://github.com/jeroenzwart/claude-gearbox/commit/301a8a3605f368521552c8941fb074781ef64231))
- **readme:** correct claims and name the known limits ([20f450d](https://github.com/jeroenzwart/claude-gearbox/commit/20f450d538ce9503782014841767ad8cf9e404ee))
## [0.1.1](https://github.com/jeroenzwart/claude-gearbox/releases/tag/v0.1.1) (2026-12-10)

### Bug Fixes

- **subagents:** look up an unlisted agent's type again ([46cd16e](https://github.com/jeroenzwart/claude-gearbox/commit/46cd16e73b4167c5f0f0e6fcf79c8884807b8d87))
- **command:** clear the cache evidence on reset ([bd63a1d](https://github.com/jeroenzwart/claude-gearbox/commit/bd63a1d07f4dc51b333c2508872cc2330ba3464f))
- **cache:** count a shift only while a five-minute cache is warm ([20e302b](https://github.com/jeroenzwart/claude-gearbox/commit/20e302bb3dd1aff1db40cdb7cde79b04a929537a))

### Tests

- cover resetting the decline count on accept ([42dd602](https://github.com/jeroenzwart/claude-gearbox/commit/42dd602f7fdb1d219395f7b97e38af109bb79388))

### Continuous Integration

- bump actions/setup-node from 4 to 7 (#1) ([99ca775](https://github.com/jeroenzwart/claude-gearbox/commit/99ca775412987b4cd579f87fd15daf8fc23154b5))
- bump actions/checkout from 4 to 7 (#2) ([3805600](https://github.com/jeroenzwart/claude-gearbox/commit/3805600961a0fc6ae785ff971cec610c260811a9))
## [0.1.0](https://github.com/jeroenzwart/claude-gearbox/releases/tag/v0.1.0) (2026-11-04)

### Features

- add gearbox mod for per-prompt reasoning effort ([11d3a84](https://github.com/jeroenzwart/claude-gearbox/commit/11d3a841d38854f0c3a974cecd98b5e10dc33d87))

### Continuous Integration

- add dependabot for github actions ([8b06e5c](https://github.com/jeroenzwart/claude-gearbox/commit/8b06e5ce49b3fa835d66d95d0b8d15531a274de4))

### Chores

- **brand:** remove the presentation board ([b7f392e](https://github.com/jeroenzwart/claude-gearbox/commit/b7f392e818eafbff7fe5dc57c85dc7076fdd4e02))
