# GOWA voice and video plugin

Free, optional direct WhatsApp calling for GOWA, including self-built and
modified hosts that implement the same protocol. No account registration,
license key or activation server is required. The plugin uses the existing
paired GOWA device and runs in the same container or on the same computer.

Plugin v0.2.2 uses protocol **1**. It reports gaps in incoming audio and the
reason the decoder last rejected a packet. Older hosts can keep using the
same protocol. One-to-one video remains experimental. MLow is the default
audio codec. The worker also supports negotiated Opus audio.
Verify the [release files](https://github.com/aldinokemal/gowa-voip-releases/releases)
with the Ed25519 public key below.

## Antivirus alerts for v0.1.0

Some antivirus engines flagged the published workers, including Microsoft
on Windows. See the [per-platform VirusTotal reports](https://github.com/aldinokemal/gowa-voip-releases/releases/tag/v0.1.0)
in the release notes.

We used Garble to obfuscate the v0.1.0 workers. [Garble issue #866](https://github.com/burrowers/garble/issues/866)
describes similar alerts for a simple Go program. The cause of the GOWA
alerts remains unconfirmed.

If your antivirus blocks the worker, leave voice disabled and keep your
antivirus protection on. [Verify the signature and checksum](#verification)
to confirm the file matches the release. If they match and the alert persists,
report the detection name and file hash to your antivirus vendor.

## Installation

Enable `WHATSAPP_VOIP_ENABLED=true` and restart the REST server.
The GOWA v10.12.0 Docker build requires the signed v0.2.2 plugin for Linux
amd64, arm64 and ARMv7 under `/opt/gowa-voip`, outside the storage volume.
A clean container can start voice without a separate plugin download.
For browser voice calls use gowa-ui v1.16.0 or later over HTTPS or localhost.
For video use gowa-ui v1.19.0 or later, a browser with H.264 WebCodecs support
and a server reporting `results.video_calls` in `GET /app/info`. See the
[call guide](https://docs.gowaoss.dev/examples/voice-calls) for WebSocket setup.
If your server pins an older version, follow the offline installation steps
below to select the signed v0.2.2 worker and restart.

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

Check `results.voip.available` and `results.voip.version` in `GET /app/info`.
Allow outbound UDP on ports 3478 and 3480 for direct relay access.
On hosts that support `GET /call/status?details=true`, check `details.media`
for the relay port, audio codec and packet counters.
With GOWA v10.12.0 and worker v0.2.2, look for `MissingAudio` and `DecodeError`
in the server's `Voice call ended` log entry. These fields appear only in the
log. Check `results.voip.version` for `0.2.2` if you still see empty values.
Proxy-routed devices keep ordinary WhatsApp functionality.
Audio recording requires the agreement of everyone on the call.

## Verification

GOWA verifies the signed manifest and binary, then checks the worker
handshake. For an independent check, obtain the public key from a trusted
copy of GOWA and compare it to this Ed25519 verification key. Save the PEM
block as `voice-public.pem`.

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
for attribution, including gopus and the Opus/SMPL reference. Third-party components
retain their respective license terms. GOWA is an independent project
and is not endorsed by Meta or WhatsApp.
