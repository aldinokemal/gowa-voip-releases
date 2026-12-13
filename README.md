# GOWA voice plugin

Free, optional direct WhatsApp calling for GOWA, including self-built and
modified hosts that implement the same protocol. No account registration,
license key or activation server is required. The plugin uses the existing
paired GOWA device and runs in the same container or on the same computer.

This repository distributes binaries for GOWA v10.2.0 and other compatible
hosts implementing voice protocol **1**. The server and dashboard have their
own release schedules. Verify the [v0.1.0 files](https://github.com/aldinokemal/gowa-voip-releases/releases/tag/v0.1.0)
with the Ed25519 public key below.

## Installation

Enable `WHATSAPP_VOIP_ENABLED=true` and restart the REST server.
The GOWA v10.2.0 Docker build includes the signed plugin for Linux
amd64, arm64 and ARMv7 under `/opt/gowa-voip`, outside the storage volume.
A clean container can start voice without a separate plugin download.
For browser calling use gowa-ui v1.16.0 or later over HTTPS or localhost.

On a native installation GOWA checks its local cache, downloads its pinned
version when necessary and validates the target, SHA-256 and Ed25519 signature
before launching. Keep the storage directory persistent and executable.
The default setting is off.

For an offline installation, download all three matching files below.
Keep them together. Set `WHATSAPP_VOIP_PLUGIN_PATH` to the binary path
inside the container or on the host, then restart.

| Host | Binary |
|---|---|
| Linux amd64 | gowa-voip-linux-amd64 |
| Linux arm64 | gowa-voip-linux-arm64 |
| Linux 32-bit ARM, including ARMv7 | gowa-voip-linux-arm |
| macOS Intel | gowa-voip-darwin-amd64 |
| macOS Apple silicon | gowa-voip-darwin-arm64 |
| Windows amd64 | gowa-voip-windows-amd64.exe |

Append `.json` and `.sig` to the full binary name, including the Windows
extension, to obtain the signed manifest and detached signature filenames.
Use the Linux target of the container when running Docker. Never bypass
signature verification. Pin a previous compatible signed bundle to roll back.

Verify `results.voip.available` in `GET /app/info`. Calls need direct relay
access. Proxy-routed devices keep ordinary WhatsApp functionality.
Audio recording requires the agreement of everyone on the call.

## Refresh an existing v0.1.0 installation

The v0.1.0 assets were rebuilt with Go 1.27.5 and Garble v0.18.0 on
13 December 2026. Only the voice worker uses Garble. IPC protocol 1,
the public verification key and the release tag are unchanged.
The latest binaries and checksums replace the original release assets.

If the first bundle is already cached, a restart can reuse it. Download a
complete matching binary, manifest and signature into a separate directory.
Set `WHATSAPP_VOIP_PLUGIN_PATH` to the new executable and restart between
calls. Do not mix old and new files. Rebuild earlier Docker images without
reusing cached plugin layers. The account stays paired.

## Verification

Garble can make `go version -m` report `unknown`. GOWA verifies the signed
manifest and binary, then checks the worker handshake. For an independent
check, obtain the public key from a trusted copy of GOWA and compare it to
this Ed25519 verification key. Save the PEM block as `voice-public.pem`.

```text
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEApcrIRyeMbj3z7k/MTXwP354zVhZjBTBLBJjkJB+H94I=
-----END PUBLIC KEY-----
```

For a complete offline bundle, keep the six executables, notices,
`SHA256SUMS` and `SHA256SUMS.sig` in one directory. Run the following
commands with OpenSSL 3 or newer and shasum.

```sh
openssl pkeyutl -verify -pubin -inkey voice-public.pem -rawin \
  -in SHA256SUMS -sigfile SHA256SUMS.sig
shasum -a 256 -c SHA256SUMS
```

For just the Linux amd64 worker, verify the detached manifest signature
before checking its platform, protocol, version and binary digest.

```sh
file=gowa-voip-linux-amd64
openssl pkeyutl -verify -pubin -inkey voice-public.pem -rawin \
  -in "$file.json" -sigfile "$file.sig"
cat "$file.json"
shasum -a 256 "$file"
```

## Third-party software

The worker includes adapted Meowcaller code and uses MLow runtime tables
from the WhatsApp Rust project. See [the third-party notices](THIRD_PARTY_NOTICES.txt)
for attribution, including the Opus/SMPL reference. Third-party components
retain their respective license terms. GOWA is an independent project
and is not endorsed by Meta or WhatsApp.
