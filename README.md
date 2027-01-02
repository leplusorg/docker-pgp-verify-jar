# PGP Verify Jar

Multi-platform Docker image and GitHub Action to verify the PGP signatures of JAR files from Maven Central or other Maven repositories with `gnupg`, for software supply chain security.

Use it as a [GitHub Action](#use-as-a-github-action) or as a [Docker image](https://hub.docker.com/r/leplusorg/pgp-verify-jar).

[![Dockerfile](https://img.shields.io/badge/GitHub-Dockerfile-blue)](pgp-verify-jar/Dockerfile)
[![GitHub Marketplace](https://img.shields.io/badge/GitHub-Marketplace-blue)](https://github.com/marketplace/actions/pgp-verify-jar)
[![Docker Build](https://github.com/leplusorg/docker-pgp-verify-jar/actions/workflows/docker-build-push.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-pgp-verify-jar/actions?query=workflow:"Docker"+branch:main)
[![Action Test](https://github.com/leplusorg/docker-pgp-verify-jar/actions/workflows/action-test.yml/badge.svg?branch=main)](https://github.com/leplusorg/docker-pgp-verify-jar/actions?query=workflow:"Action%20Test"+branch:main)
[![Docker Stars](https://img.shields.io/docker/stars/leplusorg/pgp-verify-jar)](https://hub.docker.com/r/leplusorg/pgp-verify-jar)
[![Docker Pulls](https://img.shields.io/docker/pulls/leplusorg/pgp-verify-jar)](https://hub.docker.com/r/leplusorg/pgp-verify-jar)
[![Docker Version](https://img.shields.io/github/v/release/leplusorg/docker-pgp-verify-jar?sort=semver)](https://hub.docker.com/r/leplusorg/pgp-verify-jar)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/10079/badge)](https://www.bestpractices.dev/projects/10079)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/leplusorg/docker-pgp-verify-jar/badge)](https://securityscorecards.dev/viewer/?uri=github.com/leplusorg/docker-pgp-verify-jar)

## Goal and limitations

The goal of this Docker container image is to provide an easy way to
verify JAR files signatures. Currently it can only verify files that
it downloads from a Maven repository that doesn't require
authentication and that use a certificate issues by a trusted public
CA.

This image has the benefit of being platform-agnostic and it
doesn't rely on Maven or Java. But if your goal is to validate
signatures for your project dependencies at build time and/or runtime,
there are Maven plugins (e.g.
[Verify PGP signatures](https://www.simplify4u.org/pgpverify-maven-plugin/)).
Gradle even has this feature
[out-of-the-box](https://docs.gradle.org/current/userguide/dependency_verification.html).

## Examples

Assuming that you want to see the signature of two JAR files:

```bash
docker run --rm leplusorg/pgp-verify-jar org.leplus:ristretto:2.0.0 junit:junit:4.13.1
```

You can also use the `ARTIFACTS` environment
variable to pass the list of artifacts to verify (coma-separated if
multiple):

```bash
docker run --rm -e ARTIFACTS=org.leplus:ristretto:2.0.0,junit:junit:4.13.1 leplusorg/pgp-verify-jar
```

You can also use the `KEYSERVER` environment
variable to choose a different keyserver (default is keyserver.ubuntu.com):

```bash
docker run --rm -e KEYSERVER=pgp.mit.edu leplusorg/pgp-verify-jar org.leplus:ristretto:2.0.0 junit:junit:4.13.1
```

Alternatively you can use the `--keyserver` option to achieve the same
result:

```bash
docker run --rm leplusorg/pgp-verify-jar --keyserver=pgp.mit.edu org.leplus:ristretto:2.0.0 junit:junit:4.13.1
```

> [!WARNING]
> Note that this will show you the JAR files signature information but if
> you use a public keyserver, it doesn't provide any guarantee since
> anybody can upload a key to a public keyserver and claim that it is
> owned by anyone (neither the name nor the email address associated
> with the key are verified).

There are several solutions to this issue. If you have access to
private keyserver hosting only trusted keys, you can simply use the
`KEYSERVER` environment variable or the `--keyserver` option described
above.

Otherwise, you can use the `ONLINE_KEYS` environment variable to restrict the
keys to be trusted from the server (private or public). `ONLINE_KEYS`
should contain a coma-separated list of public key IDs:

```bash
docker run --rm -e ONLINE_KEYS=6B1B9BE54C155617,85911F425EC61B51 leplusorg/pgp-verify-jar org.leplus:ristretto:2.0.0 junit:junit:4.13.1
```

Alternatively you can use the `--online-keys` option to achieve the
same result:

```bash
docker run --rm leplusorg/pgp-verify-jar --online-keys=6B1B9BE54C155617,85911F425EC61B51 org.leplus:ristretto:2.0.0 junit:junit:4.13.1
```

If the keys downloaded from the server are themselves signed by
other keys, you can import these key-signing keys first using the
`BOOTSTRAP_ONLINE_KEYS` environment variable or the
`--bootstrap-online-keys` option (again a coma-separated list of
public key IDs in both cases).

Otherwise you will see the following warning from `gpg`:
`gpg: WARNING: This key is not certified with a trusted signature!`

Finally, if you prefer to verify signatures entirely offline, you can
mount a local GnuPG directory of your choice into the Docker container
and setting the `VERIFICATION_MODE` environment variable to `offline`
(default value is `online`):

```bash
docker run --rm -e VERIFICATION_MODE=offline -v "/path/to/.gnupg:/home/default/.gnupg" leplusorg/pgp-verify-jar org.leplus:ristretto:2.0.0 junit:junit:4.13.1
```

Alternatively you can use the `--verification-mode` option to achieve
the same result:

```bash
docker run --rm -v "/path/to/.gnupg:/home/default/.gnupg" leplusorg/pgp-verify-jar --verification-mode=offline org.leplus:ristretto:2.0.0 junit:junit:4.13.1
```

In `offline` mode, all the keys present in the keyring can be used to
check the signatures. The keys cannot be restricted as with the
`ONLINE_KEYS` environment variable or the `--online-keys` option. But
the key ID used to verify each signature will be displayed in the
output so you can review them if needed. Or you can pass a keyring
containing only the acceptable keys.

In `offline` mode, you are also responsible for putting in the keyring
any key-signing key if needed.

## Use as a GitHub Action

This repository is also a GitHub Action, so you can verify the signatures of
JAR files directly in a workflow, without writing your own `docker run`
command. The step fails if any signature cannot be verified.

```yaml
jobs:
  verify:
    runs-on: ubuntu-latest
    permissions: {}
    steps:
      - name: Verify the JAR signatures
        uses: leplusorg/docker-pgp-verify-jar@a91f3ce005a47bcd7e271b81fda515c134afb755 # v2027.1.0
        with:
          artifacts: |
            org.leplus:ristretto:2.0.0
            junit:junit:4.13.1
          online-keys: 6B1B9BE54C155617, 85911F425EC61B51
```

The action doesn't need a checkout: the container downloads the artifacts and
their signatures itself, and it doesn't get access to the workspace.

> [!WARNING]
> Always set `online-keys` (or use the `offline` mode below). Without it, any
> key found on the keyserver is accepted, and anybody can upload a key to a
> public keyserver under any name, so a "Good signature" would prove nothing.

### Verifying offline

To verify against a keyring that you control instead of a keyserver, point
`gnupg-home` at a GnuPG home directory (absolute, or relative to the
workspace) and set `verification-mode: offline`. Only that directory is
mounted into the container. For example, with a keyring built from keys
committed to your repository:

```yaml
steps:
  - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    with:
      persist-credentials: false
  - name: Create a keyring with the trusted keys
    shell: bash
    run: |
      mkdir -m 700 "${RUNNER_TEMP}/gnupg"
      gpg --homedir "${RUNNER_TEMP}/gnupg" --batch --import trusted-keys.asc
  - name: Verify the JAR signatures
    uses: leplusorg/docker-pgp-verify-jar@a91f3ce005a47bcd7e271b81fda515c134afb755 # v2027.1.0
    with:
      artifacts: org.leplus:ristretto:2.0.0
      verification-mode: offline
      gnupg-home: ${{ runner.temp }}/gnupg
```

In `offline` mode, every key in the keyring is trusted, so only put the keys
you accept in it (including any key-signing key you need).

### Choosing the version

The action runs the `leplusorg/pgp-verify-jar` image matching the release you
pin it to: `leplusorg/docker-pgp-verify-jar@v2027.1.0` runs image
`leplusorg/pgp-verify-jar:2027.1.0`. The action reads the version from its own
code (the [`VERSION`](VERSION) file, which is also what names each release), so
pinning to the release's full commit SHA works the same way and is the safest
option, since a SHA cannot be moved like a tag can. That is the form the
examples above use:

```yaml
- uses: leplusorg/docker-pgp-verify-jar@a91f3ce005a47bcd7e271b81fda515c134afb755 # v2027.1.0
```

Because the image version, the GitHub release and the Git tag are always the
same value, pinning the action gives you a reproducible image without any
extra configuration, and Dependabot or Renovate can update the pin (using the
trailing `# v2027.1.0` comment) with nothing else to keep in sync.

Versions are calendar versions, `YYYY.M.PATCH`: the image is released every
month with the package updates merged since the previous release, and the patch
number is only increased when a second release is needed in the same month.
Each release also moves the shorter `2027.1` and `2027` tags and `latest`,
which are convenient but not reproducible, so pin the full version.

A commit that is not a release (for example a branch, or `@main`) runs the
image named by its own `VERSION` file, which is normally the latest release
before it. If that version has not been released yet, the action logs a warning
and uses the `latest` image instead. You can always select a specific tag
explicitly with the `version` input.

### Inputs

| Input                   | Required | Default                | Description                                                                                                                              |
| ----------------------- | -------- | ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `artifacts`             | yes      |                        | Artifacts to verify in Gradle notation (`groupId:artifactId:version[:classifier][@packaging]`), separated by commas, spaces or newlines. |
| `online-keys`           | no       |                        | IDs of the keys to download from the keyserver and trust, separated by commas, spaces or newlines.                                       |
| `bootstrap-online-keys` | no       |                        | IDs of key-signing keys to download from the keyserver first.                                                                            |
| `keyserver`             | no       | `keyserver.ubuntu.com` | Keyserver to download the keys from.                                                                                                     |
| `verification-mode`     | no       | `online`               | `online` to download the keys from the keyserver, `offline` to only use the keyring in `gnupg-home`.                                     |
| `repo-base-url`         | no       | Maven Central          | Base URL of the Maven repository to download the artifacts and signatures from.                                                          |
| `gnupg-home`            | no       |                        | GnuPG home directory with the keyring to use, absolute or relative to the workspace. Required in `offline` mode.                         |
| `version`               | no       | pinned release         | Tag of the `leplusorg/pgp-verify-jar` image to run, e.g. `2027.1.0`.                                                                     |
| `network`               | no       | `default`              | Docker network mode. The container needs the network to download the artifacts.                                                          |

### Action security

- It runs a **released, version-tagged** image of `leplusorg/pgp-verify-jar`. A
  full version tag such as `2027.1.0` only ever points at the single build that
  was published for that release.
- The inputs are passed to the container as environment variables and are
  **never interpolated into the runner's shell**, nor into a command line.
- The container runs unprivileged (`--security-opt no-new-privileges`, mapped
  to the workflow user), without the workspace, and without the workflow's
  environment or secrets. Only the `gnupg-home` directory, if any, is mounted.

For the strongest guarantees, pin the action to the full commit SHA of a
release (see [Choosing the version](#choosing-the-version)) rather than to a
tag or to `@main`.

Each `leplusorg/pgp-verify-jar` image is published and signed with
[Sigstore](#sigstore) by this repository's own workflow, and the released image
is exactly the build that was tested (it is not rebuilt on release).

### Requirements

The action uses Docker and therefore requires a Linux runner (for example
`ubuntu-latest`) with Docker available, which is the case for GitHub-hosted
Linux runners.

## Release schedule

A new version is released automatically every month, on the third Tuesday. At
14:21 UTC that day, a workflow opens a pull request that bumps the
[`VERSION`](VERSION) file to `YYYY.M.0` for the current month, and the pull
request merges itself once the required checks pass. The build of the merge
commit then publishes the image as `YYYY.M.0`, moves the `YYYY.M`, `YYYY` and
`latest` tags to it, and creates the `vYYYY.M.0` GitHub release. So the
release normally comes out the same day, later only if a check fails and has
to be fixed first.

Additional releases in the same month (`YYYY.M.1` and so on) are only made by
hand, when a fix cannot wait for the next monthly release.

The release notes include a "Security Fixes" section listing the
vulnerabilities the release fixes: the ones that
[OSV-Scanner](https://google.github.io/osv-scanner/) reports in the image of
the previous release but no longer in the new one. Both images are compared
through the SBOMs attached to them, scanned together against the same
vulnerability database.

Between releases, the `main` tag is rebuilt on every change to the `main`
branch and every Sunday (scheduled at 00:21 UTC, although GitHub may start it
later), so that it picks up the latest package updates. The weekly rebuild is
also tagged `nightly`. Both are moving tags, not releases, so they are not
recommended for pinning.

## Software Bill of Materials (SBOM)

To get the SBOM for the latest image (in SPDX JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/pgp-verify-jar --format '{{ json (index .SBOM "linux/amd64").SPDX }}'
```

Replace `linux/amd64` by the desired platform (`linux/amd64`, `linux/arm64` etc.).

## Provenance

To get the provenance for the latest image (in JSON format), use the
following command:

```bash
docker buildx imagetools inspect leplusorg/pgp-verify-jar --format '{{ json .Provenance }}'
```

## Sigstore

[Sigstore](https://docs.sigstore.dev) is trying to improve supply
chain security by allowing you to verify the origin of an
artifact. You can verify that the image that you use was actually
produced by this repository. This means that if you verify the
signature of the Docker image, you can trust the integrity of the
whole supply chain from code source, to CI/CD build, to distribution
on Maven Central or wherever you got the image from.

You can use the following command to verify the latest image using its
sigstore signature attestation:

```bash
cosign verify leplusorg/pgp-verify-jar --certificate-identity-regexp 'https://github\.com/leplusorg/docker-pgp-verify-jar/\.github/workflows/.+' --certificate-oidc-issuer 'https://token.actions.githubusercontent.com'
```

The output should look something like this:

```text
Verification for index.docker.io/leplusorg/pgp-verify-jar:latest --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The code-signing certificate was verified using trusted certificate authority certificates

[{"critical":...
```

For instructions on how to install `cosign`, please read this [documentation](https://docs.sigstore.dev/cosign/system_config/installation/).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Security

Please read [SECURITY.md](SECURITY.md) for details on our security policy and how to report security vulnerabilities.

## Code of Conduct

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for details on our code of conduct.

## License

This project is licensed under the terms of the [LICENSE](LICENSE) file.
