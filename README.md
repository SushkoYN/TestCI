# TestCI

[![CI](https://github.com/SushkoYN/TestCI/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/SushkoYN/TestCI/actions/workflows/ci.yml)
[![Release](https://github.com/SushkoYN/TestCI/actions/workflows/release.yml/badge.svg)](https://github.com/SushkoYN/TestCI/actions/workflows/release.yml)

A sandbox iOS project for practicing CI/CD: Fastlane, GitHub Actions, match, TestFlight, and Xcode Cloud.

## CI/CD

### Pipeline overview

```mermaid
flowchart LR
    PR["Pull request"] --> LINT["SwiftLint (Actions)"]
    PR --> TEST["Build & Test (Actions)"]
    PR --> XC["Tests (Xcode Cloud)"]
    LINT --> RULE{"Ruleset: all checks green?"}
    TEST --> RULE
    RULE -->|"squash merge"| MASTER["master"]
    MASTER -->|"git tag vX.Y.Z"| REL["Release (Actions)"]
    REL --> BETA["fastlane beta: match, archive, upload"]
    BETA --> TF["TestFlight"]
```

### Workflows

| Workflow | Trigger | What it does |
|---|---|---|
| `CI` | Pull requests and pushes to `master` | Runs SwiftLint (Linux) and `fastlane test` (macOS, Xcode 27.2) |
| `Release` | Tags matching `v*` | Verifies the tag points to a commit on `master`, then runs `fastlane beta` to upload a build to TestFlight |
| `ASC check` | Manual | Verifies access to the App Store Connect API |
| `Match check` | Manual | Verifies access to the match certificates repository |

The `master` branch is protected: changes go through pull requests only, the `SwiftLint` and `Build & Test` checks are required, and force pushes are blocked.

### Releasing

```bash
git switch master && git pull
git tag v0.1.1
git push origin v0.1.1
```

The build number is taken from TestFlight (`latest_testflight_build_number + 1`), so it never has to be bumped by hand.

### Local commands

```bash
bundle install
bundle exec fastlane test          # unit tests
swiftlint lint --strict            # lint, same as CI
bundle exec fastlane sync_signing  # fetch certificates and profiles via match
```

Lanes that talk to App Store Connect or the certificates repository need the environment variables listed below.

### GitHub Actions secrets

| Name | Purpose |
|---|---|
| `ASC_KEY_ID`, `ASC_ISSUER_ID` | App Store Connect API key identifiers |
| `ASC_KEY_CONTENT` | Contents of the `.p8` key, base64-encoded |
| `MATCH_PASSWORD` | Passphrase that encrypts the certificates repository |
| `MATCH_GIT_BASIC_AUTHORIZATION` | Base64 of `username:token` with read access to the certificates repository |

Secret values are never committed to this repository.

### Xcode Cloud (for comparison)

In our measurements, unit tests take about 4.5 minutes in Xcode Cloud versus 8-9 minutes in GitHub Actions. Code signing is cloud-managed, so match is not needed there. Build numbers are kept apart from the Fastlane flow via Next Build Number in App Store Connect.
