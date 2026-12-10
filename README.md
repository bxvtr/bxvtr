<div align="center">
  <img width="100%" src="./assets/header.svg" alt="Infrastructure engineering — Linux, automation and reliability" />

  <h3>Infrastructure · Systems · Reliability</h3>

  <p>Building reproducible systems, reliable infrastructure and practical operational tooling.</p>

  <a href="#-engineering-work"><img src="https://img.shields.io/badge/Engineering-0B2447?style=for-the-badge&logo=github&logoColor=58A6FF" alt="Engineering"></a>
  <a href="#-open-source"><img src="https://img.shields.io/badge/Open%20Source-0B2447?style=for-the-badge&logo=opensourceinitiative&logoColor=58A6FF" alt="Open source"></a>
  <a href="#-how-i-work"><img src="https://img.shields.io/badge/Principles-0B2447?style=for-the-badge&logo=git&logoColor=58A6FF" alt="Principles"></a>
</div>

<br>

## ◈ Engineering focus

I build reliability-focused infrastructure and systems tooling around Linux, Kubernetes, automation and observability — with explicit system boundaries, failure handling and practical validation.

<div align="center">
  <img src="https://skillicons.dev/icons?i=linux,kubernetes,terraform,ansible,git,githubactions,bash,python,postgres,prometheus,grafana&perline=6" alt="Linux, Kubernetes, Terraform, Ansible, Git, GitHub Actions, Bash, Python, PostgreSQL, Prometheus and Grafana">
</div>

<br>

## ◈ Engineering work

<sub>01 / FEATURED SYSTEMS</sub>

<table>
<tr>
<td width="50%" valign="top">

### [TradingChassis Infrastructure](https://github.com/TradingChassis/infrastructure)
<sub>INFRASTRUCTURE · GITOPS</sub>

Reproducible OCI / MicroK8s single-node infrastructure with explicit ownership: Terraform provisions, Ansible converges, Argo CD reconciles.

- Live-validated clean-room deployment
- Reboot and post-reboot convergence
- OCI Vault-backed secrets, observability and lifecycle validation

`Terraform` `Ansible` `Kubernetes` `Argo CD`

</td>
<td width="50%" valign="top">

### [TradingChassis Ops Lab](https://github.com/TradingChassis/tradingchassis-ops-lab)
<sub>OPERATIONS · RELIABILITY</sub>

Local-first operations lab with reproducible, spec-driven workflows and artifact-backed evidence.

- Reconciliation checks, failure drills and runbooks
- File-based safety controls
- Prometheus/Grafana and NautilusTrader workflow integration

`Observability` `Operations` `Validation`

</td>
</tr>
<tr>
<td colspan="2">

### [Fedora AirVPN Kill Switch](https://github.com/bxvtr/fedora-airvpn-killswitch)
<sub>LINUX · NETWORKING · SECURITY</sub>

Ansible and Bash automation for AirVPN WireGuard on Fedora using NetworkManager and firewalld, designed for fail-closed, leak-resistant behavior on the documented path. Includes installation/runtime tooling, layered validation, installed-state verification and opt-in live lifecycle tests in disposable Fedora VMs.

`Fedora` `WireGuard` `Ansible` `Bash`

</td>
</tr>
</table>

<sub>02 / ADDITIONAL ENGINEERING</sub>

| Project | Focus |
| :--- | :--- |
| **[OCI Secrets Store CSI Driver Provider — Oracle Fork](https://github.com/TradingChassis/oci-secrets-store-csi-driver-provider)** | AMD64 + ARM64 packaging, GHCR publishing, CI guardrails and consumer integration for OCI Ampere, while retaining upstream application logic. |
| **[Timescale Access](https://github.com/bxvtr/timescale-access)** | Python tooling for PostgreSQL/TimescaleDB ingestion, hypertable management, querying and local integration tests. |

<details>
<summary><b>03 / Earlier architecture explorations</b> — legacy prototypes</summary>

<br>

These repositories document an earlier custom-engine direction, later marked legacy / architectural exploration.

| Project | Exploration |
| :--- | :--- |
| [TradingChassis Core](https://github.com/TradingChassis/core) | Deterministic event-driven decision engine: canonical events, intents, policy admission, execution control and runtime boundaries. |
| [TradingChassis Core Runtime](https://github.com/TradingChassis/core-runtime) | Runtime orchestration, local backtesting, Argo/Kubernetes workflows, OCI artifacts and self-hosted cached Kaniko builds. |

</details>

<br>

## ◈ Open source

<sub>UPSTREAM CONTRIBUTIONS</sub>

**[oci-prometheus-sd-proxy — Helm Chart](https://github.com/amaanx86/oci-prometheus-sd-proxy/pull/80)**

![Merged](https://img.shields.io/badge/PR%20%2380-Merged-8957E5?style=flat-square&logo=github&logoColor=white)

Contributed the initial Kubernetes Helm chart MVP: configurable deployment, external secret integration, security defaults, health probes, validation and usage documentation. Merged upstream and later evolved into the [production-ready Helm chart](https://github.com/amaanx86/oci-prometheus-sd-proxy/pull/88).

[**Explore all external merged pull requests →**](https://github.com/search?q=is%3Apr+author%3Abxvtr+-user%3Abxvtr+-user%3ATradingChassis+is%3Amerged&type=pullrequests)

<br>

## ◈ How I work

| Principle | Practice |
| :--- | :--- |
| **Reproducibility** | Make environments and operational workflows repeatable. |
| **Explicit ownership** | Define system boundaries and keep changes small and reviewable. |
| **Evidence over assumptions** | Trace claims to code or operational evidence; distinguish static from live validation. |
| **Security-minded defaults** | Design with failure handling and safe defaults in mind. |

I use AI-assisted development extensively and review diffs, tests, system behavior and implementation decisions before treating changes as complete.

<br>

<div align="center">
  <img width="100%" src="./assets/footer.svg" alt="Footer">
</div>
