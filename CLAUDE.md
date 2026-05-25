# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

**h4cker** is a curated cybersecurity knowledge repository maintained by Omar Santos, serving as supplementary material for his books, video courses, and live training. It contains 10,000+ references, tools, scripts, and resources organized by security domain. The primary content is Markdown documentation with some Python, Bash, and Ruby scripts.

## Common Commands

### Link Validation

The CI pipeline uses [lychee](https://github.com/lycheeverse/lychee) to validate Markdown links. To run locally:

```bash
lychee --config lychee.toml "**/*.md"
```

The `lychee.toml` excludes known false-positive URLs (e.g., Heroku SVG service).

### No Build Pipeline

This is a documentation-and-scripts repository — there is no compilation step, no package install, and no test suite to run. CI is limited to link checking and GitHub automation (greetings, stale issue management, PR assignment).

## Architecture and Structure

### Organization Model

Content is organized by security domain, not by technology. Each top-level directory is a self-contained topic (e.g., `ai_research/`, `exploit_development/`, `threat_hunting/`) with its own `README.md` as the entry point.

### Key Directories

| Directory | Contents |
|-----------|----------|
| `ai_research/` | AI/ML security — LLMs, prompt injection, RAG, fine-tuning, red teaming (17 subdirectories) |
| `programming_and_scripting_for_cybersecurity/` | Python/Bash scripts organized by topic: exploitation, log parsing, post-exploitation, recon — each subdirectory contains scripts and guides |
| `web_application_testing/` | Web security tools and techniques |
| `exploit_development/` | Exploit dev resources and examples |
| `dfir/` | Digital Forensics and Incident Response |
| `build_your_own_lab/` | Ansible/Terraform/WebSploit lab setup |
| `capture_the_flag/` | CTF challenges and resources |
| `cheat_sheets/` | Quick-reference sheets (AI, Linux) |
| `reverse_engineering/` | Reverse engineering techniques and tools |
| `threat_hunting/` | Threat hunting methodologies |
| `cloud_resources/` | Cloud security (AWS, Azure, GCP) |
| `mobile_security/` | Mobile application security |
| `iot_hacking/` | IoT and embedded device security |
| `osint/` | Open-source intelligence tools and techniques |
| `recon/` | Reconnaissance tools and techniques |
| `post_exploitation/` | Post-exploitation frameworks and payloads |
| `devsecops/` | DevSecOps practices and pipelines |
| `docker-and-k8s-security/` | Container and Kubernetes security |

### Large Reference Files

- `new_tools.md` — 2,300+ line curated tool list
- `more_tools.md` — additional tool references

### CI/CD Workflows (`.github/workflows/`)

- `link-check.yml` — runs lychee on PRs to `main`
- `greetings.yml` — welcomes first-time contributors
- `assign_pr.yml` — auto-assigns PRs
- `stale.yml` — manages stale issues/PRs

## Contributing

Contribution guidelines are in `CONTRIBUTING.md`. The project follows the Contributor Covenant Code of Conduct. PRs to `main` trigger automated link validation — fix any broken links before merging.
