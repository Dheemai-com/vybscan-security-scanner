# Vybscan: security scanner for AI-written code

Vybscan checks every pull request and push for security problems. It is built for teams whose code is written with Cursor, Claude Code, Copilot and other AI assistants.

It runs on **GitHub, GitLab and Azure Repos**. There is no CI to set up.

- Website: https://dheemai.com/vybscan/
- Install on GitHub: https://github.com/apps/vybscan
- Sign in, or connect GitLab: https://app.vybscan.com/login

This repository holds Vybscan's public docs and guides. The scanner itself is a hosted service.

## What it checks

One review on every pull request covers:

| Area | What Vybscan looks for |
|---|---|
| Your code | Injection, missing access checks, business-logic flaws, unsafe redirects, weak crypto, leaked error details |
| Dependencies | Known vulnerabilities, whether your code calls the vulnerable part, malicious packages, typosquats, made-up (hallucinated) package names, licenses |
| Secrets | API keys, tokens and passwords in code and config |
| Infrastructure as code | Terraform, CloudFormation, AWS CDK, Kubernetes, Helm, Docker, Compose, Bicep, ARM, Pulumi, Ansible |
| Coding agent settings | CLAUDE.md, AGENTS.md, .mcp.json, .claude/settings.json, .cursor/rules, .vscode/settings.json and similar |
| Hosted backends | Supabase row level security and policies, Firebase and Firestore rules |
| MCP servers | Tool arguments reaching shell, file, URL and SQL calls; keys returned in tool results |
| Your running app | Optional tests against your staging app (DAST) |
| Your cloud | Optional findings from AWS Security Hub, Google Cloud Security Command Center and Microsoft Defender for Cloud, linked to the code that created each resource |

Code languages: JavaScript, TypeScript, Python, Go, Java, PHP, C#, Ruby, Swift and shell.

Package ecosystems: npm, PyPI, Go, Maven and Gradle, Composer, NuGet, Cargo, RubyGems and Conda.

## How it works

1. Install the GitHub App, or connect a GitLab group or an Azure DevOps organization.
2. Open a pull request. Vybscan comments with what it found and adds a check.
3. Findings are reviewed before you see them, so the list stays short.
4. Mark a finding as a false positive and it stays dismissed. Fix it and the next scan shows it as fixed.

The dashboard shows every repository, what to fix first, and reports for customers and auditors (PDF, SBOM).

## Guides

- [What is the best security scanner for AI-generated code?](https://dheemai.com/blog-best-security-scanner-ai-generated-code.html)
- [How do I check a Supabase or Firebase app for missing row level security?](https://dheemai.com/blog-supabase-firebase-security-check.html)
- [How do I check Claude Code and Cursor config files for security risks?](https://dheemai.com/blog-coding-agent-config-security.html)
- [How do I scan an MCP server's code for security vulnerabilities?](https://dheemai.com/blog-mcp-server-security-scan.html)
- [What is slopsquatting, and how do I protect against it?](https://dheemai.com/blog-slopsquatting.html)
- [How do I security-audit a custom Frappe or ERPNext app?](https://dheemai.com/blog-frappe-erpnext-security-audit.html)

## Comparisons

- [Snyk alternatives](https://dheemai.com/blog-snyk-alternatives.html)
- [GitHub Advanced Security alternatives](https://dheemai.com/blog-github-advanced-security-alternatives.html)
- [Best SAST tools for startups](https://dheemai.com/blog-best-sast-tools-startups.html)
- [Vybscan vs 11 SCA and SAST tools](https://dheemai.com/blog-vybscan-sca-sast-comparison.html)

## Pricing

3 free scans to try it, with no card. Pro is quoted for your team and paid by card, monthly or yearly. Enterprise for larger organizations. See https://app.vybscan.com/pricing.

## Configuration

Add a `.Vybscan.yml` file to the root of a repository to skip paths:

```yaml
ignore_paths:
  - legacy/
  - scripts/one-off/
```

Skipped files still appear in the "Files not scanned" list, so coverage stays visible.

## Who makes it

Vybscan is made by [Dheemai](https://dheemai.com/), the security team for software companies. Questions: contact@dheemai.com.
