# Changelog

## [0.6.0](https://github.com/theurzil/gemfile-go/compare/v0.8.0...v0.6.0) (2026-01-22)


### Features

* add Gemfile.lock writer implementation ([#5](https://github.com/theurzil/gemfile-go/issues/5)) ([c5c31e2](https://github.com/theurzil/gemfile-go/commit/c5c31e21918d10a79e392adca8f773fbdc59858f))
* add gemspec directive support ([#5](https://github.com/theurzil/gemfile-go/issues/5)) ([#6](https://github.com/theurzil/gemfile-go/issues/6)) ([ecfd4bf](https://github.com/theurzil/gemfile-go/commit/ecfd4bf082ecd054b096fcd4f978290c832bbf9d))
* add platform support to Gemfile parser ([98a7f01](https://github.com/theurzil/gemfile-go/commit/98a7f012c2e8119fc05f0cd27ae5741932f31d01))
* add PostInstallMessage field to GemspecFile ([a62fb45](https://github.com/theurzil/gemfile-go/commit/a62fb458360b5854bcef167eaec1abf2c5391a84))
* add real-world benchmark with actual Gemfile ([a01f795](https://github.com/theurzil/gemfile-go/commit/a01f7950b92faf4696799f19e99d64c836340a2d))
* add variable assignment support and fix lint issues ([1450caf](https://github.com/theurzil/gemfile-go/commit/1450caff9f909305e1512f1e4313d8cb23f9029d))
* normalize Bundler output with bundler 4 ([#9](https://github.com/theurzil/gemfile-go/issues/9)) ([965b818](https://github.com/theurzil/gemfile-go/commit/965b81879414ddacd7063189ef57d9149ef7db06))
* refactor Gemfile parser with tree-sitter AST parsing ([d1e45bf](https://github.com/theurzil/gemfile-go/commit/d1e45bf66ac998834df1bf470447f70d7e9d7361))
* support Appraisal flows ([#16](https://github.com/theurzil/gemfile-go/issues/16)) ([25eb8c3](https://github.com/theurzil/gemfile-go/commit/25eb8c31a58863a5211973acd0f46c726354e143))
* support new gemlock stucture ([#8](https://github.com/theurzil/gemfile-go/issues/8)) ([e81c160](https://github.com/theurzil/gemfile-go/commit/e81c160d2b70d6ebcfdb669bb794b96aae35b9e1))


### Bug Fixes

* add testdata for examples and tests ([1fa99b4](https://github.com/theurzil/gemfile-go/commit/1fa99b404f701b0c8d622aa62f343949d5995866))
* correct test paths and add missing fixtures ([0ffa08b](https://github.com/theurzil/gemfile-go/commit/0ffa08b19d7f9681206e302eb38e0d051e7499ef))
* dedup should not remove ruby ([e087caa](https://github.com/theurzil/gemfile-go/commit/e087caa5ff21d1b967be5928f76168fa37c52198))
* handle Env with the parser ([d9c30aa](https://github.com/theurzil/gemfile-go/commit/d9c30aa7c279b3ffb55c266b934891c1953a0c91))
* normalize gnu/musl ([b7d138c](https://github.com/theurzil/gemfile-go/commit/b7d138c8d577eefb161f94e24f8153a3f3ce4a3d))
* remove debug logging from parser ([34a3307](https://github.com/theurzil/gemfile-go/commit/34a3307e2641f88a53d58e06025e420fe7649483))
* remove matrix from CI workflow ([0541f15](https://github.com/theurzil/gemfile-go/commit/0541f15d994b48475fd6b17292e6f087d12b3f0f))
* resolve all golangci-lint issues ([#2](https://github.com/theurzil/gemfile-go/issues/2)) ([9d654b1](https://github.com/theurzil/gemfile-go/commit/9d654b183aa4a51ed6e7d214f13de875d7e2e7a2))
* update CI to use golangci-lint v2 ([#3](https://github.com/theurzil/gemfile-go/issues/3)) ([a946468](https://github.com/theurzil/gemfile-go/commit/a9464686ed7d1a02a73b3606c02a347cb767a657))
* update go version to 1.25 and use go-version-file in CI ([e4271dc](https://github.com/theurzil/gemfile-go/commit/e4271dca8c8b6c00d5dcb5af668f5068a079e86b))
* update golangci-lint to v2 ([#14](https://github.com/theurzil/gemfile-go/issues/14)) ([2db2e36](https://github.com/theurzil/gemfile-go/commit/2db2e3665f88feeba88b8f7c9b46097b7de3bcdb))
* update golangci-lint to v2 in pre-commit config ([6298a7d](https://github.com/theurzil/gemfile-go/commit/6298a7d53e3662a0d28973429a6743318a81e09f))
* update tests with real-world data ([ea9aa41](https://github.com/theurzil/gemfile-go/commit/ea9aa419d0b2e996630ea6d713678f21cf0b9882))

## [0.8.0](https://github.com/contriboss/gemfile-go/compare/v0.7.3...v0.8.0) (2026-01-22)


### Features

* support Appraisal flows ([#16](https://github.com/contriboss/gemfile-go/issues/16)) ([25eb8c3](https://github.com/contriboss/gemfile-go/commit/25eb8c31a58863a5211973acd0f46c726354e143))


### Bug Fixes

* update golangci-lint to v2 ([#14](https://github.com/contriboss/gemfile-go/issues/14)) ([2db2e36](https://github.com/contriboss/gemfile-go/commit/2db2e3665f88feeba88b8f7c9b46097b7de3bcdb))

## [0.7.3](https://github.com/contriboss/gemfile-go/compare/v0.7.2...v0.7.3) (2026-01-19)


### Bug Fixes

* handle Env with the parser ([d9c30aa](https://github.com/contriboss/gemfile-go/commit/d9c30aa7c279b3ffb55c266b934891c1953a0c91))

## [0.7.2](https://github.com/contriboss/gemfile-go/compare/v0.7.1...v0.7.2) (2026-01-13)


### Bug Fixes

* dedup should not remove ruby ([e087caa](https://github.com/contriboss/gemfile-go/commit/e087caa5ff21d1b967be5928f76168fa37c52198))

## [0.7.1](https://github.com/contriboss/gemfile-go/compare/v0.7.0...v0.7.1) (2026-01-13)


### Bug Fixes

* normalize gnu/musl ([b7d138c](https://github.com/contriboss/gemfile-go/commit/b7d138c8d577eefb161f94e24f8153a3f3ce4a3d))

## [0.7.0](https://github.com/contriboss/gemfile-go/compare/v0.6.0...v0.7.0) (2026-01-13)


### Features

* normalize Bundler output with bundler 4 ([#9](https://github.com/contriboss/gemfile-go/issues/9)) ([965b818](https://github.com/contriboss/gemfile-go/commit/965b81879414ddacd7063189ef57d9149ef7db06))

## [0.6.0](https://github.com/contriboss/gemfile-go/compare/v0.5.1...v0.6.0) (2026-01-04)


### Features

* support new gemlock stucture ([#8](https://github.com/contriboss/gemfile-go/issues/8)) ([e81c160](https://github.com/contriboss/gemfile-go/commit/e81c160d2b70d6ebcfdb669bb794b96aae35b9e1))
