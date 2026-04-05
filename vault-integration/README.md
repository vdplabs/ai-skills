# Vault Cursor/Claude Skill

> **TL;DR:** We packaged a **Vault integration skill** using the same `SKILL.md` + references layout that **Cursor** and **Claude Code** (and other agents that support Agent Skills) can load. Point your tool at the folder once and the assistant picks up our auth methods, secret paths, PKI setup, and security rules — without you copying from the wiki again.

## The Problem

Every developer on the team eventually needs to touch Vault. Whether it's pulling a DB password for local dev, wiring up AppRole for a new pipeline, or issuing a TLS cert for a new service — the steps are almost never top of mind.

The result? Slack messages to the platform team. Wiki spelunking. Stack Overflow answers that reference Vault v0.9. Hardcoded tokens that somehow end up in git.

We wanted a better pattern. One that meets developers where they already are.

---

## What is this skill?

The download is a folder with **`SKILL.md`** plus **`references/`** — the usual **Agent Skills** shape. That content is **portable**: the same files work in **[Cursor](https://cursor.sh)** (e.g. under `.cursor/rules/`) and in **Claude Code**, which also discovers skills from `SKILL.md`. Install locations differ by product; follow each tool’s docs for where to unzip or symlink.

Inside Cursor, which **model** you use (Claude, GPT, etc.) is a separate setting — the skill is context for the workspace, not tied to one vendor’s model.

Think of it as a team-specific cheat sheet the assistant reads before helping you write Vault commands or review configs.

---

## What's in the Vault Skill

The skill covers everything our developers commonly need:

### 🔐 Authentication

All four methods our platform supports, with the right flags and gotchas for each:

- **Token auth** — interactive login for local dev
- **OIDC/SSO** — browser-based login with role selection
- **AppRole** — CI/CD pipelines, with a response-wrapped secret-id pattern
- **Kubernetes** — Vault Agent sidecar annotations and VSO setup

### 🗝️ KV Secrets (v2)

Read, write, patch, list, version history — with the correct `vault kv` subcommands (not raw `vault read`, which trips people up on v2 paths).

### ⚡ Dynamic Credentials

Database and AWS credential generation, lease renewal, and **auto-revoke patterns** using `trap EXIT` so leases don't pile up.

### 📜 PKI / Certificates

Issue, renew, and revoke certificates. Includes a renewal script that checks expiry and re-issues automatically.

### 🛡️ Security Rules

Baked directly into the skill so the assistant is nudged to enforce them:

- No hardcoded tokens
- No logged secrets
- Short TTLs
- Prefer dynamic creds over static ones
- Revoke leases explicitly

### 🔧 Troubleshooting Table

Common errors (`permission denied`, `secret not found`, OIDC redirect failures) with likely causes and fixes.

---

## The Magic: `@file` + Vault

The most powerful workflow we've found isn't just asking Vault questions in chat — it's combining Cursor's `@file` context with the skill.

Some prompts that actually work:

```
"Copy all secrets from @config.yaml to Vault under secret/myteam/myapp/"
```

```
"Scan @app.py for hardcoded credentials and replace them with Vault lookups"
```

```
"Read @docker-compose.yml and move all the env vars into Vault"
```

```
"Write a GitHub Actions step that authenticates to Vault using AppRole
 and injects the secrets from secret/payments/api/ as env vars"
```

The assistant reads the file, understands the structure, and generates Vault commands with your actual paths — not generic examples.

---

## Install in 3 Steps

### Option A — New project from scratch

```bash
mkdir -p .cursor/rules/vault-integration

curl -L https://vdplabs.dev/downloads/vault-integration-skill-for-developers.skill \
  -o vault-integration.skill
unzip vault-integration.skill -d .cursor/rules/
# Open Cursor — the skill is active once the files are in place
```

### Option B — Add to a shared team template repo

```text
your-template-repo/
└── .cursor/
    └── rules/
        └── vault-integration/
            ├── SKILL.md
            └── references/
                ├── auth.md
                ├── kv-scripting.md
                ├── dynamic-creds.md
                └── pki.md
```

> **Set your Vault address first.** Add this to your `~/.zshrc` or `~/.bashrc`:
>
> ```bash
> export VAULT_ADDR='https://vault.yourcompany.internal'
> ```

---

## Example Prompts to Get Started

Once installed, try these in Cursor's chat:

| What you want | Prompt |
| --- | --- |
| Login with SSO | *"How do I log into Vault with OIDC?"* |
| Inject secrets into a script | *"Load all secrets from `secret/myteam/myapp/config` as env vars in bash"* |
| AppRole for GitHub Actions | *"Write a GitHub Actions step to auth to Vault with AppRole"* |
| Migrate a config file | *"Copy all secrets from @config.yaml to Vault under `secret/myteam/myapp/`"* |
| Scan for hardcoded creds | *"Scan @app.py for hardcoded secrets and replace with Vault lookups"* |
| Generate AWS creds | *"Get temporary AWS credentials from Vault for the `data-pipeline` role"* |
| Issue a TLS cert | *"Issue a cert for `api.internal` from Vault PKI and save to files"* |
| Debug access | *"I'm getting permission denied on `secret/data/myteam/app/` — how do I diagnose it?"* |

---

## Customizing for Your Setup

The skill ships with generic placeholders. Open `SKILL.md` and update the **Platform Conventions** table with your actual values:

```markdown
| Vault address  | export VAULT_ADDR='https://vault.yourcompany.internal' |
| Namespaces     | VAULT_NAMESPACE=platform/yourteam                     |
| KV base path   | secret/yourteam/<app>/                                |
| PKI mount      | pki_int                                               |
| Default OIDC role | yourteam                                           |
```

Commit those changes back to your template repo and everyone on the team gets the update automatically on next pull.

---

## What's Next

A few things we're planning to add:

- **Terraform provider patterns** — generating Vault resources and data sources
- **Python/Go SDK snippets** — `hvac` and the official Go client
- **Policy generator** — describe what your app needs, get a least-privilege HCL policy

