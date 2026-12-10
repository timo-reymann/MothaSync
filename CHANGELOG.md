## [1.7.2](https://github.com/timo-reymann/MothaSync/compare/v1.7.1...v1.7.2) (2026-12-10)


### Bug Fixes

* curate Avalonia 12.2 package licenses so the ORT scan passes ([b0cb9f9](https://github.com/timo-reymann/MothaSync/commit/b0cb9f9a28691223452dd6c29d2e480be7186fbc))
* use the correct empty-namespace curation id for the Avalonia root package ([63513f9](https://github.com/timo-reymann/MothaSync/commit/63513f96d0fcf7795f7ef4357cc7e3cc230cfeed))

## [1.7.1](https://github.com/timo-reymann/MothaSync/compare/v1.7.0...v1.7.1) (2026-11-23)


### Bug Fixes

* curate .NET 11 package licenses to keep the ORT scan feasible ([be7381b](https://github.com/timo-reymann/MothaSync/commit/be7381baaf96b8f2e388c309476a363f0015777a))

# [1.7.0](https://github.com/timo-reymann/MothaSync/compare/v1.6.0...v1.7.0) (2026-10-24)


### Features

* **server:** log requests with controller, action, path, and duration ([#35](https://github.com/timo-reymann/MothaSync/issues/35)) ([b58e412](https://github.com/timo-reymann/MothaSync/commit/b58e412b63bfa2223a860cfcd7a853c4526d52c6))

# [1.6.0](https://github.com/timo-reymann/MothaSync/compare/v1.5.0...v1.6.0) (2026-10-24)


### Features

* **dashboard:** add ready-made Grafana dashboard ([e83ea42](https://github.com/timo-reymann/MothaSync/commit/e83ea42f0ee053c407129f372cdfbfaf0acaf2cc))

# [1.5.0](https://github.com/timo-reymann/MothaSync/compare/v1.4.1...v1.5.0) (2026-10-24)


### Features

* **server:** add hostname label to sync run metrics ([#34](https://github.com/timo-reymann/MothaSync/issues/34)) ([b703539](https://github.com/timo-reymann/MothaSync/commit/b7035399d8e3c14f85948e269fc3ca2e04411bfc))

## [1.4.1](https://github.com/timo-reymann/MothaSync/compare/v1.4.0...v1.4.1) (2026-10-18)


### Bug Fixes

* **client:** show MothaSync instead of Avalonia Application on macOS ([#28](https://github.com/timo-reymann/MothaSync/issues/28)) ([bf60c9f](https://github.com/timo-reymann/MothaSync/commit/bf60c9f65bfe6c3f7e25de7211dfdad236ad13d5))

# [1.4.0](https://github.com/timo-reymann/MothaSync/compare/v1.3.1...v1.4.0) (2026-10-18)


### Bug Fixes

* add a favicon to the homepage ([f3331b2](https://github.com/timo-reymann/MothaSync/commit/f3331b2285eccc25d073c4546bba0624833ce444))
* center the sync history rows and the warning icon ([6e00eb3](https://github.com/timo-reymann/MothaSync/commit/6e00eb3a35bf3dfcba60a801f0dbd751672646ef))
* polish the drive cards on the homepage ([59b6a96](https://github.com/timo-reymann/MothaSync/commit/59b6a96ac2ede656d337e5cc63df8fb081102dff))


### Features

* start minimized to the tray on autostart ([e285e11](https://github.com/timo-reymann/MothaSync/commit/e285e11e67a151c839c797e9ece25f83ba9bea2b))

## [1.3.1](https://github.com/timo-reymann/MothaSync/compare/v1.3.0...v1.3.1) (2026-10-18)


### Bug Fixes

* opt the homepage out of Dark Reader ([#24](https://github.com/timo-reymann/MothaSync/issues/24)) ([e492289](https://github.com/timo-reymann/MothaSync/commit/e4922895ba73d0a6668ca707571770dc745db2ea))

# [1.3.0](https://github.com/timo-reymann/MothaSync/compare/v1.2.0...v1.3.0) (2026-10-18)


### Features

* **docs:** Migrate the pages site and feed to mothasync.timo-reymann.de ([#23](https://github.com/timo-reymann/MothaSync/issues/23)) ([e07d8f6](https://github.com/timo-reymann/MothaSync/commit/e07d8f615218332c0ccc8a2eeed17ef69bc572ee))

# [1.2.0](https://github.com/timo-reymann/MothaSync/compare/v1.1.0...v1.2.0) (2026-10-18)


### Features

* publish a GitHub Pages homepage for releases ([8bfdf18](https://github.com/timo-reymann/MothaSync/commit/8bfdf18df8dd698713e50254027e1b5056f301b7)), closes [#pages](https://github.com/timo-reymann/MothaSync/issues/pages)

# [1.1.0](https://github.com/timo-reymann/MothaSync/compare/v1.0.12...v1.1.0) (2026-10-18)


### Features

* list rclone in NOTICE via an SPDX declaration ([#20](https://github.com/timo-reymann/MothaSync/issues/20)) ([b6844e2](https://github.com/timo-reymann/MothaSync/commit/b6844e241817a2bd19108bb6268f096fcc46d490))

## [1.0.12](https://github.com/timo-reymann/MothaSync/compare/v1.0.11...v1.0.12) (2026-10-18)


### Bug Fixes

* **circleci:** reload PATH after installing gh in the Windows job ([94e6c07](https://github.com/timo-reymann/MothaSync/commit/94e6c07ed76ecbbc9056e69dc51fa96ecd6f804e))

## [1.0.11](https://github.com/timo-reymann/MothaSync/compare/v1.0.10...v1.0.11) (2026-10-18)


### Bug Fixes

* **circleci:** stop the gpg agent so the Windows bootstrapper step can finish ([0923f97](https://github.com/timo-reymann/MothaSync/commit/0923f97721b4efc17c8ef0ba832bbf04ba2a416e))

## [1.0.10](https://github.com/timo-reymann/MothaSync/compare/v1.0.9...v1.0.10) (2026-10-18)


### Bug Fixes

* **circleci:** trust the release keys for bare hostnames, not URLs ([8a5ee51](https://github.com/timo-reymann/MothaSync/commit/8a5ee5122b4b01684f4ce9e385c81e490af17228))

## [1.0.9](https://github.com/timo-reymann/MothaSync/compare/v1.0.8...v1.0.9) (2026-10-18)


### Bug Fixes

* **circleci:** log the trust state and full output of the bootstrapper step ([2d53a70](https://github.com/timo-reymann/MothaSync/commit/2d53a70256908e85d7dd8ebb07b5812a7c104dc9))

## [1.0.8](https://github.com/timo-reymann/MothaSync/compare/v1.0.7...v1.0.8) (2026-10-18)


### Bug Fixes

* **circleci:** expand the key glob in PowerShell before importing it ([983dbee](https://github.com/timo-reymann/MothaSync/commit/983dbee275c50c66f36df36c2d1b69764ef2a636))

## [1.0.7](https://github.com/timo-reymann/MothaSync/compare/v1.0.6...v1.0.7) (2026-10-18)


### Bug Fixes

* **circleci:** delimit the loop variable in the feed wait message ([d5541d2](https://github.com/timo-reymann/MothaSync/commit/d5541d210dd8370d880e4c2f06c699e68d0c1010))

## [1.0.6](https://github.com/timo-reymann/MothaSync/compare/v1.0.5...v1.0.6) (2026-10-17)


### Bug Fixes

* **circleci:** run the Windows bootstrapper job in PowerShell ([daa98e0](https://github.com/timo-reymann/MothaSync/commit/daa98e07b16decb8b74c415a4643338946d0cc24))

## [1.0.5](https://github.com/timo-reymann/MothaSync/compare/v1.0.4...v1.0.5) (2026-10-17)


### Bug Fixes

* **circleci:** set a resource class on the Windows executor ([8b83cb7](https://github.com/timo-reymann/MothaSync/commit/8b83cb75e8e8f0eda48b811b0a607395d9d0a6d6))

## [1.0.4](https://github.com/timo-reymann/MothaSync/compare/v1.0.3...v1.0.4) (2026-10-17)


### Bug Fixes

* base64 the release key for the CircleCI context ([9991728](https://github.com/timo-reymann/MothaSync/commit/999172811bd88927d6c876c019b699d88ffdd861))

## [1.0.3](https://github.com/timo-reymann/MothaSync/compare/v1.0.2...v1.0.3) (2026-10-17)


### Bug Fixes

* give the release attach job an explicit repository ([fdecc90](https://github.com/timo-reymann/MothaSync/commit/fdecc9084cba8ea67ac38b3cbe1c3a728b7f7a3e))

## [1.0.2](https://github.com/timo-reymann/MothaSync/compare/v1.0.1...v1.0.2) (2026-10-17)


### Bug Fixes

* install zip in the linux build job ([f2ab5ca](https://github.com/timo-reymann/MothaSync/commit/f2ab5cac177e3da0787e513c7a25ad90a2eaa393))

## [1.0.1](https://github.com/timo-reymann/MothaSync/compare/v1.0.0...v1.0.1) (2026-10-17)


### Bug Fixes

* make release build scripts work on macOS bash and the linux image ([7defb86](https://github.com/timo-reymann/MothaSync/commit/7defb86dac6cf4bc307bd6a19570d6b437dbc003))

# 1.0.0 (2026-10-17)


### Bug Fixes

* **client:** handle failed sync runs and retries ([ea0291c](https://github.com/timo-reymann/MothaSync/commit/ea0291c88988e27994f0179b6e5ce47e128199ab))
* **client:** show the main window before the tray opens the license dialog ([e982487](https://github.com/timo-reymann/MothaSync/commit/e982487286391f1efd2f327c3bdefc86c5e301a2))


### Features

* add initial SyncMotha solution with Avalonia client UI mock ([8a2ca12](https://github.com/timo-reymann/MothaSync/commit/8a2ca125891e55ddaa04a380285a60185309c4ec))
* **client:** add cross-platform system tray icon ([144baae](https://github.com/timo-reymann/MothaSync/commit/144baae9168ff743dfb4a774f4ede5e59d92d9cc))
* **client:** add current application artwork ([50daa46](https://github.com/timo-reymann/MothaSync/commit/50daa468332bef037bf1962f262b4659bd187e16))
* **client:** add license information dialog ([62b682c](https://github.com/timo-reymann/MothaSync/commit/62b682c4275abd791f2d2f3560f2c0f3913dcf01))
* **client:** add new logo, drive artwork and status tray icons ([8c61db2](https://github.com/timo-reymann/MothaSync/commit/8c61db24e145efb8c8a6d4716f80f13a5effb330))
* **client:** add server URL field to settings ([acf837f](https://github.com/timo-reymann/MothaSync/commit/acf837ff780465c70d981ed2df13e3bf52d27fa7))
* **client:** add sync path comparison helper ([9051140](https://github.com/timo-reymann/MothaSync/commit/90511403ae4e24785552706c77686ac122d7df71))
* **client:** allow text selection and copy in the license dialog ([4a3b7ef](https://github.com/timo-reymann/MothaSync/commit/4a3b7ef67460d62b1ef96c26758458dd3cb336aa))
* **client:** bundle a NOTICE file for the license dialog ([4049fff](https://github.com/timo-reymann/MothaSync/commit/4049fffc84d737c14c59527e33e2fb599d6eeb53))
* **client:** bundle the generated NOTICE in the license dialog ([fe3c890](https://github.com/timo-reymann/MothaSync/commit/fe3c8901b1931ac69637351b9963774a66006411))
* **client:** improve transfer log details ([4efe571](https://github.com/timo-reymann/MothaSync/commit/4efe571f6f73a8ea42de2247982db59147bab748))
* **client:** persist and render real sync history logs ([78274a3](https://github.com/timo-reymann/MothaSync/commit/78274a3d3254f22ec5596862b6b544d9347879c8))
* **client:** register release builds for autostart ([0027188](https://github.com/timo-reymann/MothaSync/commit/0027188de80bcc9119a1e6247e36d442c8b63e55))
* **client:** replace template with sync app ([5e50e11](https://github.com/timo-reymann/MothaSync/commit/5e50e11087260156a8fdde192368ec6823819f9e))
* **client:** report sync outcomes and notify users ([df8e0d6](https://github.com/timo-reymann/MothaSync/commit/df8e0d690c64d13cf5865167dcf63ca07fa5b582))
* **client:** run syncs through the rclone REST API ([82e676d](https://github.com/timo-reymann/MothaSync/commit/82e676d222a930b411dea5408f701fb946c9ebbb))
* **client:** scroll the license text horizontally ([f8036a0](https://github.com/timo-reymann/MothaSync/commit/f8036a0bbecd02b2646967b639def9a83100a033))
* **client:** show application version in UI ([ef47789](https://github.com/timo-reymann/MothaSync/commit/ef47789c52a3630de3f47b461f5d44718816a21f))
* **client:** swap in new artwork, add error states and same-folder check ([310e7e6](https://github.com/timo-reymann/MothaSync/commit/310e7e6f59414593212a0626bbbb1160f8f2cb2e))
* **client:** validate duplicate sync folders in the UI ([0181d0b](https://github.com/timo-reymann/MothaSync/commit/0181d0be47d3d7b585bc63b5f24c6fdb3736814b))
* distribute releases via 0install feed and Windows bootstrapper ([7a7e648](https://github.com/timo-reymann/MothaSync/commit/7a7e6484c01262d75c6b3d24a3d51db020184385))
* **server:** add a compose sample with Prometheus ([bc1c48e](https://github.com/timo-reymann/MothaSync/commit/bc1c48ee85ee73a8e0df38811133896129af0ad9))
* **server:** build a chiseled container image ([ece7ab7](https://github.com/timo-reymann/MothaSync/commit/ece7ab77938b7e168e3135b93f69e0f1d32f1015))
* **server:** create the last-run gauges at device registration ([175c402](https://github.com/timo-reymann/MothaSync/commit/175c402dfc410090a01249d71c7a4cc869a5358d))
* **server:** expose Prometheus metrics on dedicated port ([929fef6](https://github.com/timo-reymann/MothaSync/commit/929fef6d6801f72d0c468ebb914813d3cdbea75c))
* **server:** replace template with device enrollment and run reporting API ([687d51b](https://github.com/timo-reymann/MothaSync/commit/687d51b14a0f2fe00dac94fac2c2aa9869b2a28f))
* **server:** restore per-device last-run gauges on startup ([7b13415](https://github.com/timo-reymann/MothaSync/commit/7b1341585f1194c53e0b5d55b034a93aa625e31a))
* **shared:** add protobuf contracts and run log models ([9436a30](https://github.com/timo-reymann/MothaSync/commit/9436a3029d4995f6959655732f7908f986cdf676))
