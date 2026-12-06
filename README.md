# Sidali

I build **[Flagwake](https://github.com/Sid00011/Flagwake)**, an open-source test of how an AI
security defender behaves during an incident. It runs offline, scores every decision in business
cost, and anyone can re-check a result.

[![Flagwake: two example defenders on the same 20 simulated incidents](https://raw.githubusercontent.com/Sid00011/Flagwake/main/docs/images/home.png)](https://github.com/Sid00011/Flagwake)

- **Scored in business cost.** How long the intruder held machines, the downtime the defender
  caused, data exposed and money lost, with approvals, planted instructions obeyed and actions on
  clean machines alongside.
- **Re-checkable.** `flagwake verify` re-derives every number from the stored commands. An edited
  report fails.
- **Signed results.** A run made in GitHub Actions is signed with Sigstore and numbered in a public
  log before its incidents are drawn, so a reader can see where it ran and how many tries came
  before it.
- **Any defender.** A program in any language, a model behind a chat-completions endpoint, or a
  product with its own tools through MCP or a local REST API.

```
pip install flagwake
flagwake demo
```

[Repository](https://github.com/Sid00011/Flagwake) ·
[Signed runs of hosted models](https://github.com/Sid00011/flagwake-results) ·
[DOI 10.5281/zenodo.24254877](https://doi.org/10.5281/zenodo.24254877)

## Other work

- **[k8s-cni-benchmark](https://github.com/Sid00011/k8s-cni-benchmark)**: four Kubernetes CNIs on 14 network metrics; Cilium reached 2.28 Gbps with 0 retransmissions in my tests.
- **[k8s-devsecops-project](https://github.com/Sid00011/k8s-devsecops-project)**: a Kubernetes pipeline with a Trivy CI gate, Vault secrets and Ansible.
- **[zerotrust-evasion-detection](https://github.com/Sid00011/zerotrust-evasion-detection)**: detection evasion in Zero-Trust setups, mapped to MITRE ATT&CK, with a lab and a maturity grid.
- **[cloud-cosmographer](https://github.com/Sid00011/cloud-cosmographer)**: a read-only AWS misconfiguration mapper.

Cybersecurity student, M2 SeCReTS, Université Paris-Saclay (2026–2027).

**Tools:** Python, Bash, Kubernetes, Docker, Ansible, Terraform, AWS, Burp Suite, Nmap, Wireshark,
Trivy, Vault, ELK, eBPF.
