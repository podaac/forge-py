# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
### Changed
### Deprecated
### Removed
### Fixed
### Security


## [0.10.0]

### Added
### Changed
- Bump opencv-python-headless range to ^5.1.0 (was ^4.11.0.0)
- Poetry update for release 0.10.0 (urllib3 2.8.1, jsonpath-ng 1.18.0, pyyaml 6.0.5, platformdirs 4.15.1)
- Bump GitHub Actions to their latest major tags (checkout v7, setup-python v7, cache v6, upload-artifact v7, docker login v4 / metadata v6 / build-push v7, add-to-project v2, github-script v9); snyk `@master` → `@v1`
### Deprecated
### Removed
### Fixed
### Security
- Docker image: remove build tools (gcc, gcc-c++, make) and pip, upgrade OS packages; fixes Critical/High image CVEs.


## [0.9.0]

### Added
### Changed
- poetry update python libraries
### Deprecated
### Removed
### Fixed
### Security


## [0.8.0]

### Added
### Changed
- [Issue #87](https://github.com/podaac/forge-py/issues/87): Poetry updated Python libraries for cumulus consolidation.
### Deprecated
### Removed
### Fixed
### Security


## [0.7.0]
- New functionality for shapely_linestring strategy. Now can handle NAN gaps and anomalously large distances due e.g. to platform outages.
  - New parameter max_dist
### Changed
- Updated to Python 3.12
- Updated github actions build to use arm ubuntu to build images
- Updated poetry to 2.3.2



## [0.6.0]

### Added
- Added in requester pay flag into s3 calls
### Deprecated
### Removed
### Fixed


## [0.5.0]

### Added
- Renamed project to podaac-forge-py
- Added new strategy **`shapely_linestring`** for footprinting linestrings
- Updated README.md to include sample json with shapely_linestring params
### Deprecated
### Removed
### Fixed


## [0.4.0]

### Added
- Added in forge-py fargate terraform code
- Updated and cleaned up github action
- Added new function to check for valid longitude and latitude values for granule.
### Deprecated
### Removed
### Fixed


## [0.3.0]

### Added
- Updated alpha shape algorithm with bin average thinning
- Added in open cv strategy and new algorithm for footprinting
- Updated config files structure for forge-py
  - New structure for new alpha shape and open cv strategies
- Updated documentation
- Added License
### Deprecated
### Removed
### Fixed


## [0.2.0]

### Added
- Update default footprint algorithm, now there is only one algorithm for forge-py
- Poetry update python libraries
### Deprecated
### Removed
### Fixed


## [0.1.0]

### Added
- Initial implementation for forge-py to footprint SCATSAT1_ESDR_L2_WIND_STRESS_V1.1
- Added cowvr strategy
### Deprecated
### Removed
### Fixed
