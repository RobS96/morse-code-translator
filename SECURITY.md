# Security Policy

## Supported Versions

This project is pre-1.0; only the latest release on `main` is supported
with security fixes.

| Version | Supported |
| ------- | --------- |
| latest  | ✅        |
| older   | ❌        |

## Reporting a Vulnerability

This tool has a small attack surface: it reads text/Morse strings and
plays local audio/visual output. It makes no network calls. The CLI reads
no files, and writes one only for `morse wav`: the path given to `-o`, by
way of a temporary file next to it (`.<name>.<pid>.tmp`, created only if
no file of that name exists) that is moved into place once complete. An
existing file at that path is replaced only with `--force`. The GUI writes
no files. It reads font files from a fixed list of operating-system font
paths at startup (see `morse-gui/src/fonts.rs`) and hands them to the font
renderer, and it reads the `LANGUAGE`, `LC_ALL`, `LC_MESSAGES` and `LANG`
environment variables to pick the interface language. The GUI never opens
a path taken from user input.

It's hardened as follows:

- `#![forbid(unsafe_code)]` on all three crates. This covers this
  project's own code, not its dependencies.
- The CLI validates its numeric options (`--wpm`, `--farnsworth-wpm`,
  `-u`, `-g`, and for `wav` `--tone` and `--volume`): a non-numeric, zero,
  negative, non-finite or out-of-range value, an option with its value
  missing, an unknown alphabet, and a `--farnsworth-wpm` above the
  character speed are usage errors with a non-zero exit. Options the
  chosen command does not use (for example `--wpm` with `encode`) are
  accepted and ignored without being checked, except `-o` and `--force`,
  which are usage errors outside `wav`.
- The GUI takes speeds, tone and volume from bounded sliders, and
  `morse-core` clamps every unit length it derives from a WPM value, so a
  zero/negative/absurd value cannot become an effectively-infinite sleep
  or an integer overflow.
- Audio is rendered into memory before it is played or written, and one
  rendering is capped at 172.8 million samples (an hour at 48 kHz, about
  690 MB). A longer transmission is an error from `morse wav`, and is
  shown by the GUI with the lamp alone; neither tries to allocate more.
- Input characters with no Morse code are left out of the output. The CLI
  names them in a warning on stderr; the GUI lists them in its status
  line.
- Release builds enable integer overflow checks.
- `cargo deny check` (advisory DB, license allowlist, banned/duplicate
  deps, source registries — see `deny.toml`) and `cargo vet check` run in
  CI on every push/PR and gate releases.
- Release archives are published with SHA-256 checksum files and GitHub
  build provenance attestations; verify a download with
  `gh attestation verify <file> --repo RobS96/morse-code-translator
  --signer-workflow RobS96/morse-code-translator/.github/workflows/ci.yml`.
  The attestation is also attached to the release as
  `morse-<version>-provenance.sigstore.json` for `--bundle` verification.
- Every pull request runs GitHub's dependency review (known-vulnerable
  or wrongly licensed additions fail it), and OpenSSF Scorecard grades
  the repository weekly with the results published to
  [scorecard.dev](https://scorecard.dev/viewer/?uri=github.com/RobS96/morse-code-translator).
- `morse-core`'s text and Morse parsers, the signal planner and the audio
  scheduler are fuzzed with libFuzzer (`fuzz/`, `fuzz.yml`): a minute per
  target on every change, fifteen minutes weekly.
- A release is published only from a signed, annotated tag that GitHub
  verifies, on a commit that is already on `main`; the workflow checks
  both before it publishes, and that the tag matches the version the
  binaries report.

If you still find a security issue:

1. **Do not** open a public issue.
2. Report it privately through
   [GitHub private vulnerability reporting](https://github.com/RobS96/morse-code-translator/security/advisories/new)
   (the **"Report a vulnerability"** button under the
   [Security tab](https://github.com/RobS96/morse-code-translator/security)),
   or contact the maintainer through their
   [GitHub profile](https://github.com/RobS96).
3. Include steps to reproduce, the version (`morse --version`) and the
   potential impact.

What happens next:

* **Acknowledgement** within 7 days.
* **Assessment** (severity using CVSS v4.0, affected versions) within 14 days.
* **Fix target**: 30 days for high and critical issues, 90 days otherwise,
  coordinated with you.
* **Disclosure**: a GitHub Security Advisory with a CVE identifier for any
  confirmed vulnerability in a release, crediting you (in the advisory and in
  [`CHANGELOG.md`](https://github.com/RobS96/morse-code-translator/blob/main/CHANGELOG.md)) unless you prefer
  otherwise. This follows coordinated vulnerability disclosure as described
  in ISO/IEC 29147 and CISA's guidance; we will not take legal action against
  good-faith research that follows this policy.
