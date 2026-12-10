<div align="center">
  <img width="100%" src="./assets/systems-hero.svg" alt="bxvtr — Infrastructure engineering. Reliability by design.">
</div>

## 01 / Selected engineering

<a href="https://github.com/TradingChassis/infrastructure"><img width="100%" src="./assets/systems-infrastructure.svg" alt="TradingChassis Infrastructure — reproducible OCI and MicroK8s infrastructure"></a>

<a href="https://github.com/TradingChassis/tradingchassis-ops-lab"><img width="49%" src="./assets/systems-ops.svg" alt="TradingChassis Ops Lab — operational reliability"></a>
<a href="https://github.com/bxvtr/fedora-airvpn-killswitch"><img width="49%" src="./assets/systems-vpn.svg" alt="Fedora AirVPN Kill Switch — fail-closed networking"></a>

<details>
<summary>Technical details &amp; additional engineering</summary>

**TradingChassis Infrastructure** — Terraform provisions OCI resources, Ansible converges Linux and MicroK8s, Argo CD owns long-lived cluster state. Live-validated clean-room deployment, reboot convergence, OCI Vault-backed secrets, observability and lifecycle validation.

**TradingChassis Ops Lab** — Local-first, spec-driven operational workflows, artifact-backed evidence, reconciliation checks, failure drills, runbooks, file-based safety controls, Prometheus/Grafana and NautilusTrader integration.

**Fedora AirVPN Kill Switch** — Ansible/Bash automation for AirVPN WireGuard with NetworkManager and firewalld; fail-closed, leak-resistant behavior on the documented path, layered validation, installed-state verification and opt-in live lifecycle tests in disposable Fedora VMs.

**[OCI Secrets Store CSI Driver Provider — Oracle Fork](https://github.com/TradingChassis/oci-secrets-store-csi-driver-provider)** — AMD64/ARM64 packaging, GHCR publishing, CI guardrails and consumer integration for OCI Ampere, retaining upstream application logic.

**[Timescale Access](https://github.com/bxvtr/timescale-access)** — Python tooling for PostgreSQL/TimescaleDB ingestion, hypertables, querying and local integration testing.

**Earlier architecture explorations (legacy):** [TradingChassis Core](https://github.com/TradingChassis/core) explored deterministic events, intents, policy admission and execution boundaries; [Core Runtime](https://github.com/TradingChassis/core-runtime) explored orchestration, backtesting, Argo/Kubernetes workflows, OCI artifacts and cached Kaniko builds.

</details>

## 02 / Open source

<a href="https://github.com/amaanx86/oci-prometheus-sd-proxy/pull/80"><img width="100%" src="./assets/systems-oss.svg" alt="Merged PR #80 — initial Kubernetes Helm chart MVP"></a>

[All external merged pull requests ↗](https://github.com/search?q=is%3Apr+author%3Abxvtr+-user%3Abxvtr+-user%3ATradingChassis+is%3Amerged&type=pullrequests)

<details>
<summary>Contribution details</summary>

Initial Kubernetes Helm chart MVP with configurable deployment, external secret integration, security defaults, health probes, validation and documentation; merged upstream and later evolved into the [production-ready Helm chart](https://github.com/amaanx86/oci-prometheus-sd-proxy/pull/88).

</details>

## 03 / Engineering principles

<img width="100%" src="./assets/systems-principles.svg" alt="Reproducibility, explicit boundaries, secure defaults, evidence-driven engineering">

<details>
<summary>How I work</summary>

I build reliability-focused infrastructure and systems tooling around Linux, Kubernetes, automation and observability. I prefer small, reviewable changes, explicit ownership boundaries, failure handling and validation that makes technical claims traceable to code or operational evidence. I distinguish static validation from live validation.

I use AI-assisted development extensively and review diffs, tests, system behavior and implementation decisions before treating changes as complete.

</details>

<div align="center"><sub>B X V T R &nbsp; / &nbsp; S Y S T E M S</sub></div>
