# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added
- Initial version
- Add Python 3.15 support
- Add `colima_id` field to `sdev_docker_images` entries to select the Colima profile for each image

### Changed
- Set `DOCKER_HOST` to the image's Colima profile `docker.sock` in `drn-*`, `dxt-*`, and `drno-*` aliases so each alias is self-contained
