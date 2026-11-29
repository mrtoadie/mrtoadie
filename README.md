```yaml
# /home/toadie/.profile
name: Toadie
role: Cloud Engineer (M365) · Linux & Kubernetes enthusiast
distro: ["Arch Linux", "NixOS"]
shell: zsh
editor: neovim (nvchad)
motto: "self-hosted, self-broken, self-fixed"
```

<br clear="all"/>

Hey! I'm Toadie — professionally at home in Microsoft 365 cloud engineering, privately at home in the terminal. I run a 4-node **k3s cluster on Raspberry Pi 4s** and build my own tooling instead of waiting for someone else to write it.

## 🖥️ Currently running in my homelab

A live dashboard with real cluster metrics — collected by shell scripts, pushed via the GitHub API, rendered as a fully static site. No backend, no database, no framework:

**→ [mrtoadie.github.io](https://github.com/mrtoadie/mrtoadie.github.io) — the repo that serves itself.**
**→ [See the live site](https://mrtoadie.github.io)**

The cluster feed updates every 5 minutes. If the cluster is down, the page degrades gracefully to demo data and tells you why. Of course it does. I built it that way after it broke. 😄

![k3s](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/mrtoadie/mrtoadie.github.io/main/data/badge.json&style=for-the-badge&logo=k3s)
![pods](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/mrtoadie/mrtoadie.github.io/main/data/badge-pods.json&style=for-the-badge&logo=kubernetes&labelColor=10263e)
![telemetry](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/mrtoadie/mrtoadie.github.io/main/data/badge-telemetry.json&style=for-the-badge&logo=raspberrypi&labelColor=0d2f18)

## 🔧 Selected projects

| Project                                                                  | What it does                                                                         |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| **[go-kubecontext-switcher](https://github.com/mrtoadie/go-kubecontext-switcher)** | A fast, interactive Kubernetes context switcher for the terminal |
| **[go-clustercheck](https://github.com/mrtoadie/go-clustercheck)**       | Kubernetes production-readiness audit as a single static Go binary.                  |
| **[lab](https://github.com/mrtoadie/lab)**                               | personal lab environment                                                             |
| **[go-check-cert](https://github.com/mrtoadie/go-check-cert)**           | Go CLI for certificate validation — expiry, issuer and SANs at a glance              |
| **[go-velero-manager](https://github.com/mrtoadie/go-velero-manager)**   | Interactive TUI for managing Velero backups in Kubernetes (Charm Huh, no Bubble Tea) |
| **[kvm-configurator](https://github.com/mrtoadie/kvm-configurator)**     | Declarative KVM VMs — define specs instead of typing `virt-install` flags            |
| **[mrtoadie.github.io](https://github.com/mrtoadie/mrtoadie.github.io)** | Static portfolio + live k3s dashboard, fed by a bash pipeline                        |
| **[dotfiles](https://github.com/mrtoadie/dotfiles)**                     | My Linux dotfiles — for inspiration, or copy what you like                           |

More configs, manifests and the collector pipeline behind the dashboard live in my [lab](https://github.com/mrtoadie/lab).

## 🛠️ Toolbox

#### Main Linux Distributions

![Arch](https://img.shields.io/badge/Arch%20Linux-1793D1?logo=arch-linux&logoColor=fff&style=for-the-badge) ![NixOS](https://img.shields.io/badge/NIXOS-5277C3?logo=nixos&logoColor=white&style=for-the-badge)

#### Interessets & Skills

![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5?logo=kubernetes&logoColor=white&style=for-the-badge) ![k3s](https://img.shields.io/badge/k3s-ffd6c3?logo=k3s&logoColor=black&style=for-the-badge) ![Ansible](https://img.shields.io/badge/ansible-%231A1918?logo=ansible&logoColor=white&style=for-the-badge) ![Docker](https://img.shields.io/badge/docker-%230db7ed?logo=docker&logoColor=white&style=for-the-badge) ![Go](https://img.shields.io/badge/go-%2300ADD8?logo=go&logoColor=white&style=for-the-badge) ![Bash](https://img.shields.io/badge/bash-%23121011?logo=gnu-bash&logoColor=white&style=for-the-badge) ![Git](https://img.shields.io/badge/git-%23F05033?logo=git&logoColor=white&style=for-the-badge) ![YAML](https://img.shields.io/badge/yaml-white?logo=yaml&logoColor=151515&style=for-the-badge)

## 📊 Stats

![](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=mrtoadie&theme=github_wihte)
![](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=mrtoadie&theme=github_wihte)
![](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=mrtoadie&theme=github_wihte)
