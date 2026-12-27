# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0](https://github.com/brightmeows/bms-resource-toolbox/releases/tag/bms_res_tb_infra-v0.1.0) - 2026-12-27

### Added

- *(cli)* interactive menu mode

### Fixed

- *(ci)* restore green Rust workflow baseline

### Other

- *(fs)* 用 std::fs::set_times 替代 filetime ([#76](https://github.com/brightmeows/bms-resource-toolbox/pull/76))
- *(deps)* 升级 zip 到 9.3.0 ([#72](https://github.com/brightmeows/bms-resource-toolbox/pull/72))
- *(domain)* parallelize work-dir iterators with tokio spawn+semaphore
- optimize #[expect] attributes — remove 8 unnecessary suppressions
- add clippy.toml and align workspace lints with drive-pal-rs
- 拆分单 crate 为 workspace（domain/infra/cli） ([#22](https://github.com/brightmeows/bms-resource-toolbox/pull/22))
