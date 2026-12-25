# Changelog

What changed in each release of `HaoZeke/vpn-proxyjump`.

- - -
## [v2.1.0](https://github.com/HaoZeke/vpn-proxyjump/compare/v2.0.0..v2.1.0) - 2026-12-17
#### Bug Fixes
- Generate the host keys of the SSH server when the container starts, and no longer when the image is built. A volume at `/etc/ssh/host_keys` keeps them, so that a new image no longer causes a mismatch in `known_hosts`.

- - -
## [v2.0.0](https://github.com/HaoZeke/vpn-proxyjump/compare/v1.1.0..v2.0.0) - 2026-03-17
#### Features
- **BREAKING**: the variables `SSH_USER_NAME` and `SSH_AUTHORIZED_KEY` set the SSH user and the public key when the container starts. The build argument `USER_PUBLIC_KEY` is gone.
- The variable `VPN_TOTP` answers a second factor without a prompt.

#### Bug Fixes
- Unlock the account of the new user, as OpenSSH 10 refuses a public key for a locked one.
- Write log lines to standard error. On standard output they went into the pipe with the credentials.
- Write the configuration of the SSH server as a whole, in place of edits with `sed`.

- - -
## [v1.1.0](https://github.com/HaoZeke/vpn-proxyjump/compare/v1.0.0..v1.1.0) - 2026-02-15
#### Documentation
- Publish the README as the home page of the project.

- - -
## [v1.0.0](https://github.com/HaoZeke/vpn-proxyjump/releases/tag/v1.0.0) - 2026-02-15
#### Features
- Connect with OpenConnect or OpenFortiVPN, and connect again after a lost connection.
- Take the password from a variable or a file.
- Stop cleanly, and report the health of the tunnel to Docker.
- Include `socat` and `mosh`.
- Build images for several architectures.

