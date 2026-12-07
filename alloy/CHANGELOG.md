# Changelog

Generated from the commits touching this app. Versions are
`<upstream version>.<release>`: an upstream update resets the release to 0.

## 1.22.0.1

### Dependencies

- pin curl and jq for Renovate ([#8](https://github.com/jannis-a/homeassistant-apps/pull/8))

## 1.22.0.0

### Dependencies

- update docker.io/grafana/alloy docker tag to v1.22.0 ([#6](https://github.com/jannis-a/homeassistant-apps/pull/6))

## 1.21.3.2

### Fixes

- drop cAdvisor's "Found node without any CPU" warnings ([#4](https://github.com/jannis-a/homeassistant-apps/pull/4))

## 1.21.3.1

### Features

- **Breaking:** metrics_token and logs_token instead of *_api_key ([#3](https://github.com/jannis-a/homeassistant-apps/pull/3))

  They are sent as bearer tokens. Set them again after the update.

## 1.21.3.0

### Features

- add the Grafana Alloy app ([#1](https://github.com/jannis-a/homeassistant-apps/pull/1))
