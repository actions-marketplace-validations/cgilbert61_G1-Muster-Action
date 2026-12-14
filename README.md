# G1 Muster — GitHub Action

Thin composite GitHub Action for **[G1 Muster](https://github.com/cgilbert61/G1-Muster)** (G1163RT Security Labs · `#0284C7`). Zero telemetry, zero scanning logic in the Action itself — it downloads the pinned, SHA-256-verified Linux release binary of `muster`, scans your declared repository directory, uploads **SARIF 2.1.0** to GitHub Code Scanning, and enforces an exact-count policy gate.

## What It Finds

- **Certificates & Keystores:** PEM/DER (`.pem`, `.crt`, `.cer`, `.der`), PKCS#12 (`.p12`, `.pfx`), Java Keystores (`.jks`, `cacerts`), and embedded kubeconfig certs
- **Classical Signing Keys:** Unpaired `.key`, `id_ed25519`, `id_rsa`, `id_ecdsa` (flags missing `.mldsa65` companion keys)
- **TLS / SSH / Data-Plane Configs:** nginx, Apache, HAProxy, OpenSSH (`sshd_config`), PostgreSQL, MySQL, Redis, HashiCorp Vault, plus deterministic YAML, JSON, and Java `.properties` TLS/cipher keys (Spring Boot, Envoy, Kubernetes, Traefik)
- **Optional Live TLS Endpoints:** Pass `tls-targets` to probe live TLS 1.3 (`X25519MLKEM768`) negotiation and compute deterministic ML-DSA handshake latency estimates

## Usage

```yaml
- uses: cgilbert61/G1-Muster-Action@v1
  with:
    path: .
    fail-on: harvestable-now
```

### With Live TLS Targets & Dual-Signed Posture / CBOM Artifacts

```yaml
- uses: cgilbert61/G1-Muster-Action@v1
  with:
    path: .
    tls-targets: |
      api.example.com:443
      auth.example.com:443
    fail-on: harvestable-now
    muster-version: v2.2.0
    signing-key: ${{ secrets.MUSTER_SIGNING_KEY }}
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `path` | `.` | Repository directory to scan as declared scope (skips `.git`, `node_modules`, `vendor`). |
| `tls-targets` | `""` | Optional newline- or comma-separated `host:port` TLS endpoints to probe. |
| `fail-on` | `harvestable-now` | Exact-count policy gate: `harvestable-now`, `classical-only`, or `none`. |
| `muster-version` | `v2.2.0` | Pinned `cgilbert61/G1-Muster` release tag verified against `SHA256SUMS.txt`. |
| `signing-key` | `""` | Optional G1 Muster Ed25519 + ML-DSA-65 key JSON. When omitted, emits SARIF 2.1.0 only and logs why no signed posture record was created. |

## Outputs

| Output | Description |
|---|---|
| `sarif-file` | Path to the generated SARIF 2.1.0 JSON report (`muster.sarif.json`). |
| `posture-file` | Path to the dual-signed DSSE posture record (`muster-posture.dsse.json`, empty when `signing-key` is omitted). |
| `cbom-file` | Path to the CycloneDX 1.6 CBOM (`muster-cbom.json`, empty when `signing-key` is omitted). |

## Limits

- **Repo scope only:** A repository run covers **only** the declared `path` (plus any explicit `tls-targets`); everything outside the repo is attested as `never_declared` in the signed `CoverageStatement`. It does not inspect your cloud accounts, OS certificate stores, or remote servers.
- **No source-code regex guessing:** G1 Muster inspects real certificates, keys, and structured TLS/SSH configuration files — it does not pattern-match application source code for crypto API calls.
- **Full estate posture & safe remediation:** For full multi-host, Windows/macOS cert store, container, and AWS/Azure/GCP estate scans with rollback-protected fixes, use **[cgilbert61/G1-Muster](https://github.com/cgilbert61/G1-Muster)**.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
