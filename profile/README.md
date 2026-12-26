# Quorum Seal Group (QSG)

**Offline, zero-telemetry cybersecurity and hybrid post-quantum (`Ed25519` + NIST FIPS 204 `ML-DSA-65`) verification tooling for regulated engineering teams.**

Quorum Seal Group builds offline-first tools that keep critical systems under local control. Signing, containment, and verification run on your own machines: no cloud account, no telemetry, and no recurring SaaS fees on Solo or Team licenses.

Website: **https://quorumsealgroup.com/**

## Commercial products

Use code **`LAUNCH20`** for 20% off Solo, Team, and Complete Bundle licenses through January 4, 2027.

### QSG Watchdog v1.0.1

Cross-platform offline host containment and verifiable audit evidence for Windows and Linux.

- Holds watched jobs inside hard operating-system limits
- Independent emergency stop for a runaway job and its child processes
- Tamper-evident offline audit records that can be checked without the cloud
- Zero telemetry and zero phone-home

**Pricing:** Solo `$495` one-time · Team `$2,450` one-time · Enterprise `$8,500+/yr`

**https://quorumsealgroup.com/watchdog/**

### QSG SealSign v1.0.0

Offline hybrid post-quantum signing engine for releases, AI model weights, and build artifacts.

- Hybrid signatures: `Ed25519` + NIST FIPS 204 `ML-DSA-65`
- Dual hashing: `SHA-256` and `SHA-512`
- Fail-closed verification with pinned public keys
- Windows, Linux, and macOS

**Pricing:** Solo `$395` one-time · Team `$1,950` one-time · Enterprise `$6,500+/yr`

**https://quorumsealgroup.com/sealsign/**

Interactive browser verification demo: **https://quorumsealgroup.com/sealsign/#live-demo**

### QSG Complete Bundle

QSG Watchdog and QSG SealSign together.

**Pricing:** Solo `$750` one-time (saves `$140`) · Team `$3,750` one-time (saves `$650`)

### Enterprise and air-gap custody engagements

- Air-Gap Custody Playbook & 3-Site Ceremony Kit — `$3,500+` inquiry
- Fixed-price enterprise hardening and setup — `$2,500`–`$15,000+`
- Enterprise Annual Licensing for QSG Watchdog and QSG SealSign

**https://quorumsealgroup.com/enterprise/**

## Free and open verification tools

These tools check signed bundles, checksums, and audit evidence. They do not replace the commercial signing and containment products.

| Tool | What it is | Link |
| --- | --- | --- |
| `qsg-verify` v1.0.1 | MIT-licensed, zero-dependency offline verifier (Python 3 wheel and source package) | [GitHub](https://github.com/quorumsealgroup/qsg-verify) · [v1.0.1 release](https://github.com/quorumsealgroup/qsg-verify/releases/tag/v1.0.1) |
| `qsg-ci-templates` v1.0.0 | SHA-256-pinned, fail-closed verification templates for GitLab CI, Jenkins, CircleCI, Docker, and Kubernetes | [GitHub](https://github.com/quorumsealgroup/qsg-ci-templates) · [v1.0.0 release](https://github.com/quorumsealgroup/qsg-ci-templates/releases/tag/v1.0.0) |
| `qsg-verify-action` | Offline SHA-256 artifact and checksum-manifest verifier for GitHub Actions | [GitHub](https://github.com/quorumsealgroup/qsg-verify-action) |
| `security-posture` | Public security posture, release checksums, and offline verification documentation | [GitHub](https://github.com/quorumsealgroup/security-posture) |
| SealSign live demo | Browser verification demo that recomputes dual hashes and checks hybrid signatures locally | [https://quorumsealgroup.com/sealsign/#live-demo](https://quorumsealgroup.com/sealsign/#live-demo) |
| Free offline tools | Verification tools, hardening checklist, self-assessment, and briefings | [https://quorumsealgroup.com/tools/](https://quorumsealgroup.com/tools/) |

Install `qsg-verify` v1.0.1 from the GitHub release wheel:

```bash
pip install https://github.com/quorumsealgroup/qsg-verify/releases/download/v1.0.1/qsg_verify-1.0.1-py3-none-any.whl
```

Or with Homebrew:

```bash
brew install quorumsealgroup/tap/qsg-verify
```

## Self-serve enterprise procurement and partners

Security and purchasing teams can download the vendor review packet directly:

- Compliance and vendor review: **https://quorumsealgroup.com/compliance/**
- [SIG Lite Security Questionnaire (PDF)](https://quorumsealgroup.com/compliance/QSG-Security-Questionnaire-SIG-Lite.pdf)
- [Vendor Onboarding Sheet (PDF)](https://quorumsealgroup.com/compliance/QSG-Vendor-Onboarding-Sheet.pdf)

vCISO, MSP, and consultancy partners earn a 20% referral commission. Referred clients can use **`PARTNER15`** for 15% off at checkout.

- Partner program: **https://quorumsealgroup.com/partners/**
- Enterprise engagements: **https://quorumsealgroup.com/enterprise/**

Stripe checkout delivers instant signed download receipts through `downloads.quorumsealgroup.com`, with dual `SHA-256` and `SHA-512` verification.

## Highest standards

Hybrid post-quantum signatures (`Ed25519` + `ML-DSA-65`), dual `SHA-256` and `SHA-512` hashing, fail-closed verification, zero cloud telemetry, and offline first-run EULA acceptance.

## Official channels

| Channel | Link |
| --- | --- |
| X | https://x.com/QuorumSealGroup |
| Bluesky | https://bsky.app/profile/quorumsealgroup.bsky.social |
| Mastodon | https://mastodon.social/@quorumsealgroup |
| LinkedIn | https://www.linkedin.com/company/quorum-seal-group/ |
| Dev.to | https://dev.to/quorumsealgroup |
| Hashnode | https://quorumsealgroup.hashnode.dev |
| Product Hunt | https://www.producthunt.com/products/qsg-watchdog |

## Contact

- Email: **hello@quorumsealgroup.com**
- Phone: **+1 (302) 927-8495**
