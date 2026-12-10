# Changelog

## [0.6.4](https://github.com/johnbr/ha-teslamate-cards/compare/v0.6.3...v0.6.4) (2026-12-10)


### Bug Fixes

* show SoC in the Trip card's Drives table ([#44](https://github.com/johnbr/ha-teslamate-cards/issues/44)) ([84a858f](https://github.com/johnbr/ha-teslamate-cards/commit/84a858f6d5b3feaa3ade905aab9c2e011e145659)), closes [#43](https://github.com/johnbr/ha-teslamate-cards/issues/43)

## [0.6.3](https://github.com/johnbr/ha-teslamate-cards/compare/v0.6.2...v0.6.3) (2026-10-19)


### Bug Fixes

* fit the route map on HA 2026.10's MapLibre ha-map ([#22](https://github.com/johnbr/ha-teslamate-cards/issues/22)) ([caf277e](https://github.com/johnbr/ha-teslamate-cards/commit/caf277eeb786685f3a0b4fdb6c91b800eb30e636))

## [0.6.2](https://github.com/johnbr/ha-teslamate-cards/compare/v0.6.1...v0.6.2) (2026-10-19)


### Bug Fixes

* refuse query vars a query does not declare, and match them literally ([#20](https://github.com/johnbr/ha-teslamate-cards/issues/20)) ([b8aec6c](https://github.com/johnbr/ha-teslamate-cards/commit/b8aec6ca6c24de3a6ba1a50be6cc09a4a301261c))

## [0.6.1](https://github.com/johnbr/ha-teslamate-cards/compare/v0.6.0...v0.6.1) (2026-10-14)


### Bug Fixes

* rescope the Drives stat row to the selected drive ([#18](https://github.com/johnbr/ha-teslamate-cards/issues/18)) ([a3cc2b9](https://github.com/johnbr/ha-teslamate-cards/commit/a3cc2b9de7c32b8efda21f5190e5d5644a584806))

## [0.6.0](https://github.com/johnbr/ha-teslamate-cards/compare/v0.5.1...v0.6.0) (2026-09-02)


### Features

* size the route map to the route's own shape ([#11](https://github.com/johnbr/ha-teslamate-cards/issues/11)) ([f00d59c](https://github.com/johnbr/ha-teslamate-cards/commit/f00d59c3ca0bb9e98cd0394198f20b890164c173))

## [0.5.1](https://github.com/johnbr/ha-teslamate-cards/compare/v0.5.0...v0.5.1) (2026-08-11)


### Bug Fixes

* key the card resource URL on the bundle contents ([#9](https://github.com/johnbr/ha-teslamate-cards/issues/9)) ([232ad2c](https://github.com/johnbr/ha-teslamate-cards/commit/232ad2c84665f560b9d2ec02acc2cf33d0fc23c2))

## [0.5.0](https://github.com/johnbr/ha-teslamate-cards/compare/v0.4.0...v0.5.0) (2026-08-11)


### Features

* M7 Statistics card, the per-period rollup ([#7](https://github.com/johnbr/ha-teslamate-cards/issues/7)) ([9109d5d](https://github.com/johnbr/ha-teslamate-cards/commit/9109d5da40e465c61f078f2f4500b6087616662a))

## [0.4.0](https://github.com/johnbr/ha-teslamate-cards/compare/v0.3.1...v0.4.0) (2026-08-08)


### Features

* draw route maps on the Drives and Trip cards ([#5](https://github.com/johnbr/ha-teslamate-cards/issues/5)) ([6427efb](https://github.com/johnbr/ha-teslamate-cards/commit/6427efb1f4be8f6aa4b9a3dfa140e5edffd1cbc1))

## [0.3.1](https://github.com/johnbr/ha-teslamate-cards/compare/v0.3.0...v0.3.1) (2026-08-08)


### Bug Fixes

* never ask uPlot for a zero-size point marker ([#3](https://github.com/johnbr/ha-teslamate-cards/issues/3)) ([72ea3c7](https://github.com/johnbr/ha-teslamate-cards/commit/72ea3c729c50d3a2860636ee9d7e721ea6ccb91d))

## [0.3.0](https://github.com/johnbr/ha-teslamate-cards/compare/v0.2.0...v0.3.0) (2026-08-08)


### Features

* M5 Trip card, the retrospective journey view ([f22c871](https://github.com/johnbr/ha-teslamate-cards/commit/f22c871a4410b26d9300adbb63ba02a7a3016e1d))


### Bug Fixes

* source the card version from the module URL, not a baked-in constant ([9490f51](https://github.com/johnbr/ha-teslamate-cards/commit/9490f5156ad7a7843861c6f49791d6599cea078f))

## [0.2.0](https://github.com/johnbr/ha-teslamate-cards/compare/v0.1.0...v0.2.0) (2026-08-08)


### Features

* M1 data layer -- pool, macro translation, config flow, websocket ([e67d06c](https://github.com/johnbr/ha-teslamate-cards/commit/e67d06cd15d3a0fc2d1eba1c66f44cb96adbfe84))
* M2 Vampire Drain card, end to end ([f566039](https://github.com/johnbr/ha-teslamate-cards/commit/f566039063c4ef38d6f3a6b865a98e43f2ecf322))
* M3 Drives and Charges cards on a shared table component ([0bdee28](https://github.com/johnbr/ha-teslamate-cards/commit/0bdee28d185a53495512da842c0fc89ec2fb3ce9))
* M4 Battery Health and Charging Stats cards, with uPlot charts ([d14a0c4](https://github.com/johnbr/ha-teslamate-cards/commit/d14a0c46ee18b686da6f984d5795396b1932e3d1))


### Bug Fixes

* build the TLS context off the event loop ([a987ab9](https://github.com/johnbr/ha-teslamate-cards/commit/a987ab939fae6545b435e4ff35d1a9c340b04f29))
