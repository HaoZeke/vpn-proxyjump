# Changelog

## [2.1.1] - 2026-12-30

### Documentation

- Add canonical, OpenGraph, Twitter Card, JSON-LD, `robots.txt`, `sitemap.xml`, `llms.txt`, and social preview card to the published manual at `https://vpnproxyjump.rgoswami.me/`.

### Build

- Pin the Alpine base image digest and add explicit workflow permissions and release configuration.

## [2.1.0] - 2026-12-23

- Generate SSH host keys at runtime instead of build time so `/etc/ssh/host_keys` persists across image rebuilds.

## [2.0.0] - 2026-08-01

- Configure SSH user and public key at runtime via `SSH_USER_NAME` and `SSH_AUTHORIZED_KEY`.
- Add `VPN_TOTP` support and write logs to stderr.

## [1.0.0] - 2026-03-01

- Initial OpenConnect and OpenFortiVPN container image with OpenSSH ProxyJump support.
