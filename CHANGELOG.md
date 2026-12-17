# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

## [4.0.1](https://github.com/MapColonies/geoserver-polygon-parts/compare/v4.0.0...v4.0.1) (2026-12-17)


### Helm Changes

* **deps:** bump nginx subchart 2.5.0 -&gt; 2.6.1 ([#64](https://github.com/MapColonies/geoserver-polygon-parts/issues/64)) ([c7845ff](https://github.com/MapColonies/geoserver-polygon-parts/commit/c7845ffea87335e63a73dceaa07f9675d02c4e8f))

## [4.0.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v3.3.2...v4.0.0) (2026-10-27)


### ⚠ BREAKING CHANGES

* read geoserver credentials from an external secret by default ([#61](https://github.com/MapColonies/geoserver-polygon-parts/issues/61))

### Helm Changes

* read geoserver credentials from an external secret by default ([#61](https://github.com/MapColonies/geoserver-polygon-parts/issues/61)) ([af180be](https://github.com/MapColonies/geoserver-polygon-parts/commit/af180be158d61f7ef9031f936d18b014e9886fd3))

## [3.3.2](https://github.com/MapColonies/geoserver-polygon-parts/compare/v3.3.1...v3.3.2) (2026-09-24)


### Helm Changes

* **deps:** bump nginx subchart 2.3.1 -&gt; 2.5.0 ([#56](https://github.com/MapColonies/geoserver-polygon-parts/issues/56)) ([3b3fb47](https://github.com/MapColonies/geoserver-polygon-parts/commit/3b3fb4768bd6af3a666eadac7489df32acb05bbc))

## [3.3.1](https://github.com/MapColonies/geoserver-polygon-parts/compare/v3.3.0...v3.3.1) (2026-08-03)


### Bug Fixes

* **helm:** upgrade nginx chart to 2.3.1 and drop pinned image tag ([#50](https://github.com/MapColonies/geoserver-polygon-parts/issues/50)) ([21797e0](https://github.com/MapColonies/geoserver-polygon-parts/commit/21797e000fa5e8063ea0590f9058c984053f1945))

## [3.3.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v3.2.0...v3.3.0) (2026-07-16)


### Miscellaneous Chores

* force alignment to rc track ([bae146f](https://github.com/MapColonies/geoserver-polygon-parts/commit/bae146f330a7d9bd8cf93ec37b412f31fa8d9b5f))

## [3.2.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v3.1.0...v3.2.0) (2026-04-27)


### Features

* **helm:** update nginx version to 2.1.6 in Chart.yaml  ([#42](https://github.com/MapColonies/geoserver-polygon-parts/issues/42)) ([7d0a488](https://github.com/MapColonies/geoserver-polygon-parts/commit/7d0a488ca715491551d3e11cd2faee3374343cc7))

## [3.1.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v3.0.0...v3.1.0) (2026-04-19)


### Features

* **helm:** update nginx  and dependencies for geoserver(MAPCO-10123) ([#36](https://github.com/MapColonies/geoserver-polygon-parts/issues/36)) ([99f0fc0](https://github.com/MapColonies/geoserver-polygon-parts/commit/99f0fc0bdbced3a0d6539825694bb512e40e6295))

## [3.0.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.1.6...v3.0.0) (2026-02-16)


### ⚠ BREAKING CHANGES

* Update side car and helm (MAPCO-4963) ([#9](https://github.com/MapColonies/geoserver-polygon-parts/issues/9))

### Features

* geoserver persistent dataDir (MAPCO-4961, MAPCO-4983) ([#7](https://github.com/MapColonies/geoserver-polygon-parts/issues/7)) ([63421ca](https://github.com/MapColonies/geoserver-polygon-parts/commit/63421ca18695384e4b448237c54cfdf775ac1402))
* new attributes + configure to readonly ([#4](https://github.com/MapColonies/geoserver-polygon-parts/issues/4)) ([699ea56](https://github.com/MapColonies/geoserver-polygon-parts/commit/699ea569886a24e62ae93c2235711e9a7c0866b2))
* reload geoserver on NFS change (MAPCO-7825) ([#15](https://github.com/MapColonies/geoserver-polygon-parts/issues/15)) ([b723d65](https://github.com/MapColonies/geoserver-polygon-parts/commit/b723d65a8a3eeb7035d8d7f07d123e406f9b8266))
* telemetry envs ([#12](https://github.com/MapColonies/geoserver-polygon-parts/issues/12)) ([1170b7a](https://github.com/MapColonies/geoserver-polygon-parts/commit/1170b7acefd46daf8ea9646bf97483d693ab8c30))
* this first PR implement the basic logic of configure geoserver as wfs service for PP ([#1](https://github.com/MapColonies/geoserver-polygon-parts/issues/1)) ([4fb5490](https://github.com/MapColonies/geoserver-polygon-parts/commit/4fb5490479da1db8ab9a9ed1f86c2999e7aa5947))
* Update side car and helm (MAPCO-4963) ([#9](https://github.com/MapColonies/geoserver-polygon-parts/issues/9)) ([b14729c](https://github.com/MapColonies/geoserver-polygon-parts/commit/b14729c61c4319aa6562c57c82dc38b2fe347532))
* update workflows and configurations for maintenance and node version (MAPCO-9820) ([#19](https://github.com/MapColonies/geoserver-polygon-parts/issues/19)) ([dc63f42](https://github.com/MapColonies/geoserver-polygon-parts/commit/dc63f4282178df4d17a75e036c79195d26adbcdb))


### Bug Fixes

* add configMap ([#13](https://github.com/MapColonies/geoserver-polygon-parts/issues/13)) ([659932f](https://github.com/MapColonies/geoserver-polygon-parts/commit/659932fed453826c84a2bec2f1f7a8e9eec51ee7))
* change naming of release products ([#2](https://github.com/MapColonies/geoserver-polygon-parts/issues/2)) ([608543d](https://github.com/MapColonies/geoserver-polygon-parts/commit/608543da6afff339b566db3c9a145eb8b278dcd7))
* client max body size ([#14](https://github.com/MapColonies/geoserver-polygon-parts/issues/14)) ([34907b9](https://github.com/MapColonies/geoserver-polygon-parts/commit/34907b98a3b56fe61fad45e7ccf3a9c324accd3e))
* get LayerName as original productId and Type from catalog(MAPCO-5241) ([#10](https://github.com/MapColonies/geoserver-polygon-parts/issues/10)) ([b118dd9](https://github.com/MapColonies/geoserver-polygon-parts/commit/b118dd9ec543afc85af6fe69fa19070a3bdd1cd9))
* helm modifications ([#8](https://github.com/MapColonies/geoserver-polygon-parts/issues/8)) ([65f7155](https://github.com/MapColonies/geoserver-polygon-parts/commit/65f7155e11cc40d0dd7f87b114083fdac1f77d3a))
* log ([#11](https://github.com/MapColonies/geoserver-polygon-parts/issues/11)) ([25be8ae](https://github.com/MapColonies/geoserver-polygon-parts/commit/25be8ae46cc5ae20ab14307312f5259b32af568c))
* remove proxy hide headers cors ([#16](https://github.com/MapColonies/geoserver-polygon-parts/issues/16)) ([a7ca382](https://github.com/MapColonies/geoserver-polygon-parts/commit/a7ca382ad6a27f8a5f26401eabd566e3957db112))
* workflow ([8f0e937](https://github.com/MapColonies/geoserver-polygon-parts/commit/8f0e9371f539276cf3e4a092570d9ad523fade96))

### [2.1.6](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.1.4...v2.1.6) (2025-12-31)

### [2.1.5](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.1.4...v2.1.5) (2025-12-21)

### [2.1.4](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.1.3...v2.1.4) (2025-06-24)

### [2.1.3](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.1.2...v2.1.3) (2025-06-24)


### Features

* reload geoserver on NFS change (MAPCO-7825) ([#15](https://github.com/MapColonies/geoserver-polygon-parts/issues/15)) ([b723d65](https://github.com/MapColonies/geoserver-polygon-parts/commit/b723d65a8a3eeb7035d8d7f07d123e406f9b8266))


### Bug Fixes

* remove proxy hide headers cors ([#16](https://github.com/MapColonies/geoserver-polygon-parts/issues/16)) ([a7ca382](https://github.com/MapColonies/geoserver-polygon-parts/commit/a7ca382ad6a27f8a5f26401eabd566e3957db112))

### [2.1.2](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.1.1...v2.1.2) (2024-12-15)


### Bug Fixes

* client max body size ([#14](https://github.com/MapColonies/geoserver-polygon-parts/issues/14)) ([34907b9](https://github.com/MapColonies/geoserver-polygon-parts/commit/34907b98a3b56fe61fad45e7ccf3a9c324accd3e))

### [2.1.1](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.1.0...v2.1.1) (2024-12-11)


### Bug Fixes

* add configMap ([#13](https://github.com/MapColonies/geoserver-polygon-parts/issues/13)) ([659932f](https://github.com/MapColonies/geoserver-polygon-parts/commit/659932fed453826c84a2bec2f1f7a8e9eec51ee7))

## [2.1.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.0.2...v2.1.0) (2024-12-11)


### Features

* telemetry envs ([#12](https://github.com/MapColonies/geoserver-polygon-parts/issues/12)) ([1170b7a](https://github.com/MapColonies/geoserver-polygon-parts/commit/1170b7acefd46daf8ea9646bf97483d693ab8c30))

### [2.0.2](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.0.1...v2.0.2) (2024-11-18)


### Bug Fixes

* log ([#11](https://github.com/MapColonies/geoserver-polygon-parts/issues/11)) ([25be8ae](https://github.com/MapColonies/geoserver-polygon-parts/commit/25be8ae46cc5ae20ab14307312f5259b32af568c))

### [2.0.1](https://github.com/MapColonies/geoserver-polygon-parts/compare/v2.0.0...v2.0.1) (2024-11-14)


### Bug Fixes

* get LayerName as original productId and Type from catalog(MAPCO-5241) ([#10](https://github.com/MapColonies/geoserver-polygon-parts/issues/10)) ([b118dd9](https://github.com/MapColonies/geoserver-polygon-parts/commit/b118dd9ec543afc85af6fe69fa19070a3bdd1cd9))

## [2.0.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.1.5...v2.0.0) (2024-10-31)


### ⚠ BREAKING CHANGES

* Update side car and helm (MAPCO-4963) (#9)

### Features

* Update side car and helm (MAPCO-4963) ([#9](https://github.com/MapColonies/geoserver-polygon-parts/issues/9)) ([b14729c](https://github.com/MapColonies/geoserver-polygon-parts/commit/b14729c61c4319aa6562c57c82dc38b2fe347532))

### [1.1.5](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.1.4...v1.1.5) (2024-10-15)


### Bug Fixes

* workflow ([8f0e937](https://github.com/MapColonies/geoserver-polygon-parts/commit/8f0e9371f539276cf3e4a092570d9ad523fade96))

### [1.1.4](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.1.3...v1.1.4) (2024-10-15)

### [1.1.3](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.1.2...v1.1.3) (2024-10-15)

### [1.1.2](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.1.1...v1.1.2) (2024-10-15)

### [1.1.1](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.1.0...v1.1.1) (2024-10-15)


### Bug Fixes

* helm modifications ([#8](https://github.com/MapColonies/geoserver-polygon-parts/issues/8)) ([65f7155](https://github.com/MapColonies/geoserver-polygon-parts/commit/65f7155e11cc40d0dd7f87b114083fdac1f77d3a))

## [1.1.0](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.0.2...v1.1.0) (2024-10-15)


### Features

* geoserver persistent dataDir (MAPCO-4961, MAPCO-4983) ([#7](https://github.com/MapColonies/geoserver-polygon-parts/issues/7)) ([63421ca](https://github.com/MapColonies/geoserver-polygon-parts/commit/63421ca18695384e4b448237c54cfdf775ac1402))
* new attributes + configure to readonly ([#4](https://github.com/MapColonies/geoserver-polygon-parts/issues/4)) ([699ea56](https://github.com/MapColonies/geoserver-polygon-parts/commit/699ea569886a24e62ae93c2235711e9a7c0866b2))

### [1.0.2](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.0.1...v1.0.2) (2024-06-27)

### [1.0.1](https://github.com/MapColonies/geoserver-polygon-parts/compare/v1.0.0...v1.0.1) (2024-06-26)


### Bug Fixes

* change naming of release products ([#2](https://github.com/MapColonies/geoserver-polygon-parts/issues/2)) ([608543d](https://github.com/MapColonies/geoserver-polygon-parts/commit/608543da6afff339b566db3c9a145eb8b278dcd7))

## 1.0.0 (2024-06-26)


### Features

* this first PR implement the basic logic of configure geoserver as wfs service for PP ([#1](https://github.com/MapColonies/geoserver-polygon-parts/issues/1)) ([4fb5490](https://github.com/MapColonies/geoserver-polygon-parts/commit/4fb5490479da1db8ab9a9ed1f86c2999e7aa5947))
