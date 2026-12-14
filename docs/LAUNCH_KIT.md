# G1 Muster Action (`v1.0.0`) — Ready-to-Publish Launch Kit

Use this kit to publish **`cgilbert61/G1-Muster-Action`** to the GitHub Marketplace, submit PRs to curated awesome-lists, and announce the launch across LinkedIn, Hacker News, Reddit, and Dev.to.

---

## 1. GitHub Marketplace Release (`v1.0.0`)

- **Release URL:** `https://github.com/cgilbert61/G1-Muster-Action/releases/new?tag=v1.0.0`
- **Tag:** `v1.0.0` (with floating major tag `v1` pointing at `v1.0.0`)
- **Publish to GitHub Marketplace:** Check **"Publish this Action to the GitHub Marketplace"**
- **Primary Category:** `Security`
- **Secondary Category:** `Code Scanning`
- **Release Title:** `G1 Muster Action v1.0.0 — Zero-Telemetry Post-Quantum Cryptography Scanner`

### Release Body (Copy-Paste)
```markdown
## G1 Muster Action v1.0.0

Official thin composite GitHub Action for **[G1 Muster](https://github.com/cgilbert61/G1-Muster)** (pinned to `v2.2.0`, verified against `SHA256SUMS.txt`).

### Highlights
- **Repo Mode (`muster scan <path>`):** Deterministically inspects PEM/DER certificates, PKCS#12 (`.p12`/`.pfx`), Java Keystores (`.jks`, `cacerts`), kubeconfig certs, unpaired classical signing keys, nginx/Apache/HAProxy/OpenSSH/data-plane configs, and structured YAML/JSON/Java `.properties` TLS configs — **zero regex guessing on application source code**.
- **GitHub Code Scanning Native:** Uploads **SARIF 2.1.0** automatically (`harvestable-now` → `error`, `forge-later` → `warning`, `breaks-at-q` → `note`).
- **Exact-Count Policy Gate:** Enforce `--fail-on harvestable-now`, `classical-only`, or `none` (no readiness scores or arbitrary grades).
- **Optional Dual-Signed Provenance:** Supply `signing-key` to emit and upload an **Ed25519 + ML-DSA-65 (FIPS 204)** dual-signed DSSE posture record and **CycloneDX 1.6 CBOM** as workflow artifacts.

### 5-Line Quickstart
```yaml
- uses: cgilbert61/G1-Muster-Action@v1
  with:
    path: .
    fail-on: harvestable-now
```

For full multi-host, Windows/macOS cert store, container, and AWS/Azure/GCP estate scans with rollback-protected fixes, see **[cgilbert61/G1-Muster](https://github.com/cgilbert61/G1-Muster)**.
```

---

## 2. Curated Awesome-List PRs

### A. `sdras/awesome-actions` (Security Section)
- **Markdown Entry:**
  ```markdown
  - [G1 Muster](https://github.com/cgilbert61/G1-Muster-Action) - Zero-telemetry post-quantum cryptography scanner for repos (certs, keys, TLS/SSH configs) with SARIF 2.1.0 Code Scanning upload, CycloneDX 1.6 CBOM, and exact-count policy gate.
  ```
- **PR Title:** `Add G1 Muster Action (Post-Quantum Cryptography Scanner)`
- **PR Body:**
  ```markdown
  Adds **G1 Muster** (`cgilbert61/G1-Muster-Action`), an Apache-2.0 composite GitHub Action for deterministic post-quantum cryptography (PQC) scanning in CI.

  - Inspects certificates (PEM/DER/PKCS#12/JKS/kubeconfig), classical signing keys, and structured TLS/SSH configs (nginx, Apache, HAProxy, OpenSSH, YAML/JSON/Java `.properties`) — no regex guessing on source code.
  - Uploads SARIF 2.1.0 to GitHub Code Scanning and enforces an exact-count policy gate (`harvestable-now`, `classical-only`, `none`).
  - Downloads a pinned, SHA-256-verified static Go binary with zero telemetry.
  ```

### B. `awesome-pqc` (Tools / CI & CBOM Section)
- **Markdown Entry:**
  ```markdown
  - [G1 Muster Action](https://github.com/cgilbert61/G1-Muster-Action) — GitHub Action wrapper for [G1 Muster](https://github.com/cgilbert61/G1-Muster): deterministic repo PQC scanning, ML-DSA handshake latency estimation, SARIF 2.1.0 Code Scanning upload, and optional Ed25519 + ML-DSA-65 (FIPS 204) dual-signed DSSE posture & CycloneDX 1.6 CBOM artifacts.
  ```
- **PR Title:** `Add G1 Muster Action (GitHub Action for PQC Repo Scanning & CBOM)`
- **PR Body:**
  ```markdown
  Adds `cgilbert61/G1-Muster-Action` (Apache 2.0), a thin composite GitHub Action for deterministic post-quantum cryptography scanning in CI, backed by the standalone single-binary [G1 Muster](https://github.com/cgilbert61/G1-Muster) engine.
  ```

---

## 3. Launch Drafts

### A. LinkedIn (Executive / AppSec Audience)
> Most "quantum readiness" tools either hand you a vague readiness score or run noisy regexes over your source code.
>
> Today we're open-sourcing **G1 Muster Action (`cgilbert61/G1-Muster-Action@v1`)** — a 5-line, zero-telemetry GitHub Action (Apache 2.0) that brings deterministic post-quantum cryptography checks directly into pull requests:
>
> - Inspects **real cryptographic artifacts** in your repo: PEM/DER certs, PKCS#12/JKS keystores, kubeconfig certs, unpaired classical signing keys, and structured TLS/SSH configs (nginx, Apache, HAProxy, OpenSSH, Spring Boot `.properties`, Envoy/Traefik/K8s YAML & JSON).
> - Separates immediate **harvest-now, decrypt-later (`harvestable-now`)** exposure from **`forge-later`** and **`breaks-at-q`** — exact counts only, never made-up readiness scores.
> - Uploads **SARIF 2.1.0** straight into GitHub Code Scanning and optionally attaches an **Ed25519 + ML-DSA-65 (FIPS 204)** dual-signed DSSE posture record and **CycloneDX 1.6 CBOM**.
> - Downloads a pinned, SHA-256-verified static binary — zero telemetry, zero external SaaS account required.
>
> Repo & 30-second fork demo: https://github.com/cgilbert61/G1-Muster-Action
> Full estate scanner & safe fixer (Windows/Linux/macOS + AWS/Azure/GCP): https://g1163rt.ai/muster
>
> #PostQuantumCryptography #PQC #AppSec #DevSecOps #GitHubActions #CBOM #NIST

### B. Show HN
- **Title:** `Show HN: G1 Muster Action – Deterministic PQC scanner for GitHub Actions (no source-code regexes)`
- **Body:**
  ```text
  We built G1 Muster Action (Apache 2.0) because most PQC scanners in CI either grep source code for "RSA" (drowning teams in false positives) or require a hosted SaaS agent.

  Repo: https://github.com/cgilbert61/G1-Muster-Action
  Core engine: https://github.com/cgilbert61/G1-Muster

  What it actually does:
  - Thin composite action with zero scanning logic of its own; downloads a pinned, SHA-256-verified static Go binary (`muster`).
  - Deterministically parses real certificates (PEM/DER/PKCS#12/JKS/kubeconfig), classical signing keys (flagging missing `.mldsa65` companion keys), and structured TLS/SSH configs (nginx, Apache, HAProxy, OpenSSH, PostgreSQL/MySQL/Redis/Vault, plus known TLS keys in YAML/JSON/Java `.properties`).
  - Never pattern-matches application source code and never computes a "quantum readiness score" — exact class counts and ordered exposure queue (`harvestable-now` -> `forge-later` -> `breaks-at-q`) only.
  - Emits SARIF 2.1.0 to GitHub Code Scanning and enforces `fail-on: harvestable-now | classical-only | none`.
  - If you pass an optional `signing-key`, it also uploads an Ed25519 + ML-DSA-65 (FIPS 204) dual-signed DSSE posture record and CycloneDX 1.6 CBOM; without a key it runs in unsigned SARIF-only mode and logs explicitly why no signed record was created.
  - Honest scope boundary: a repo run attests only `<path>` as scanned and everything outside it as `never_declared`.

  Feedback welcome — especially on config formats or keystore types we should add next.
  ```

### C. `r/netsec`
- **Title:** `[Open Source] G1 Muster Action: Zero-telemetry PQC repo scanner (certs, JKS/PKCS#12, TLS/SSH configs) + SARIF 2.1.0 & CBOM 1.6`
- **Body:**
  ```markdown
  Sharing an Apache-2.0 GitHub Action we just released for catching classical-only TLS/SSH configs, unpaired signing keys, and certs in CI without regex-scanning source code or phoning home:

  - **Action repo:** https://github.com/cgilbert61/G1-Muster-Action
  - **Core Go binary & estate scanner:** https://github.com/cgilbert61/G1-Muster

  Key design choices:
  1. **Zero telemetry & pinned SHA-256 verification:** Downloads the static Linux binary from GitHub Releases and verifies `SHA256SUMS.txt` before execution.
  2. **Deterministic parsers only:** Inspects PEM/DER, PKCS#12, JKS (`0xFEEDFEED`), kubeconfig certs, nginx/Apache/HAProxy/OpenSSH/DB/Vault configs, and known TLS keys in YAML/JSON/Java `.properties`.
  3. **Exact counts, no scores:** Maps `harvestable-now` to SARIF `error`, `forge-later` to `warning`, `breaks-at-q` to `note`, and gates PRs via `muster gate --fail-on`.
  4. **Optional live TLS probing & handshake latency projection:** Pass `tls-targets` to probe live TLS 1.3 (`X25519MLKEM768`) and project ML-DSA cert-chain flight sizes against the 14,600 B ICW and 64 KB oversize threshold.

  There is a planted-faults vs. clean acceptance workflow right in `.github/workflows/acceptance.yml` if you want to inspect the output.
  ```

### D. 3-Minute Dev.to Tutorial
- **Title:** `Add Post-Quantum Cryptography (PQC) Checks to Your GitHub Actions in 60 Seconds`
- **Tags:** `security`, `githubactions`, `devops`, `opensource`
- **Body:**
  ```markdown
  Preparing for post-quantum cryptography (NIST FIPS 203/204/205) doesn't have to start with a six-month consulting engagement. You can catch classical-only TLS configs, legacy Spring Boot/Traefik/nginx settings, and unpaired signing keys on every pull request in under a minute.

  ## Step 1: Add `.github/workflows/pqc.yml`

  ```yaml
  name: PQC Posture Check
  on: [pull_request, push]

  permissions:
    contents: read
    security-events: write

  jobs:
    muster:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - uses: cgilbert61/G1-Muster-Action@v1
          with:
            path: .
            fail-on: harvestable-now
  ```

  ## Step 2: Review Alerts in GitHub Code Scanning

  G1 Muster uploads a **SARIF 2.1.0** report automatically:
  - **`error` (`harvestable-now`):** Classical-only TLS/SSH key exchange vulnerable to harvest-now, decrypt-later.
  - **`warning` (`forge-later`):** Unpaired classical signing keys and certificates.
  - **`note` (`breaks-at-q`):** Longer-horizon classical cryptographic assets.

  ## Step 3 (Optional): Emit Dual-Signed Posture & CycloneDX 1.6 CBOM

  Generate a local Ed25519 + ML-DSA-65 (FIPS 204) keypair with `muster keygen`, store the JSON in `secrets.MUSTER_SIGNING_KEY`, and pass `signing-key: ${{ secrets.MUSTER_SIGNING_KEY }}`. Your workflow will automatically attach `muster-posture.dsse.json` and `muster-cbom.json` as build artifacts.

  ## What's Next?
  A repo scan covers only your repository (and any optional `tls-targets`). When you're ready to inventory live Linux/Windows servers, OS certificate stores, Docker containers, and AWS/Azure/GCP accounts with rollback-protected fixes, check out **[G1 Muster](https://github.com/cgilbert61/G1-Muster)**.
  ```
