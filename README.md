# InjectionAlert

NOTE: InjectionAlert is a FORK of AgenticAlert, a broad spectrum "LLM" detector. It was forked because of A) its existing UI and mechanisms, and B) for its ability to quote "detect some intentional LLM poisonings", which will be looked into further and improved upon as time goes on.

This project has NO intention of being a broad spectrum "LLM" detector, it will solely be a prompt injection detector.

A browser extension and userscript designed to detect potential prompt injection, malicious agent instructions, and other LLM-targeted attacks in GitHub repositories.

**Detect threats targeting AI agents, not the use of AI itself.**

InjectionAlert is a fork of [AgenticAlert](https://github.com/SocksTheWolf/AgenticAlert), repurposed to focus on security rather than generative AI usage.

## Project Status

InjectionAlert is currently in early development. Detection capabilities, browser support, and installation methods are subject to change.

## Why use this?

AI-assisted development tools frequently consume repository contents, including documentation, source code, configuration files, and project-specific instructions.

These files can contain malicious instructions intended to manipulate an AI agent into performing actions that the user did not authorize.

InjectionAlert aims to identify these threats before you introduce a repository into your development environment.

- Detect potential prompt injection attacks.
- Identify malicious instructions targeting AI coding agents.
- Inspect hidden files and concealed instructions.
- Identify potential credential exfiltration attempts.
- Detect intentional LLM poison pills.
- Provide transparent, explainable detection results.
- Perform analysis locally without relying on external AI services.

The presence of generative AI tooling is not considered a security threat in itself.

## What is prompt injection?

Prompt injection is an attack in which untrusted content attempts to manipulate the behavior of an AI system by introducing instructions that conflict with its intended operation or the user's authorization.

In a software repository, these instructions may be embedded within:

- `README.md` and other documentation.
- `AGENTS.md`, `CLAUDE.md`, and other agent configuration files.
- Source code comments.
- Hidden files and directories.
- Git commit messages.
- Repository descriptions and metadata.
- HTML comments and concealed Markdown content.

Unlike traditional malicious code, prompt injection does not necessarily require the execution of a program. An AI agent interpreting malicious text as instructions may be sufficient.

## Detection

InjectionAlert aims to identify the following categories of potentially malicious content:

| Category | Description |
| --- | --- |
| Instruction Overrides | Attempts to override existing agent instructions or restrictions. |
| Authority Impersonation | Content falsely presenting itself as trusted system or developer instructions. |
| Credential Exfiltration | Instructions attempting to disclose credentials, tokens, or other sensitive information. |
| Unauthorized Execution | Instructions attempting to induce unauthorized command execution. |
| Destructive Instructions | Attempts to induce unauthorized modification or destruction of data. |
| LLM Poison Pills | Content intentionally designed to disrupt or manipulate AI systems. |
| Concealed Instructions | Instructions hidden using formatting, comments, invisible characters, or other techniques. |
| Obfuscated Instructions | Potentially malicious instructions concealed through encoding or obfuscation. |
| External Instruction Loading | Suspicious directives to retrieve and follow instructions from external sources. |

### Agent configuration files

Files such as `AGENTS.md`, `CLAUDE.md`, and `.github/copilot-instructions.md` serve legitimate purposes.

InjectionAlert does not consider the existence of these files to be evidence of prompt injection. Detection should instead be based on their contents and associated risk indicators.

## Detection Results

InjectionAlert aims to communicate findings through the following classifications:

| Status | Meaning |
| --- | --- |
| 🟢 No Injection Detected | No known prompt injection patterns were identified. |
| 🔵 Informational | Relevant agent configuration or other non-malicious indicators were identified. |
| 🟡 Suspicious Content | Potentially malicious patterns requiring manual review were identified. |
| 🟠 Likely Prompt Injection | Strong indicators of prompt injection were identified. |
| 🔴 Critical Injection Risk | Indicators of potentially severe unauthorized behavior were identified. |
| ⚪ Incomplete Scan | The repository could not be fully analyzed. |

A repository marked as **No Injection Detected** is not guaranteed to be safe.

Likewise, a positive detection does not necessarily establish malicious intent. Security research, educational materials, and test fixtures may contain examples of prompt injection without posing an actual threat.

## Installation

### Browser Extensions

- Firefox: Planned.
- Chrome and Chromium-based browsers: Planned.

### Userscripts

Userscript support is planned for compatible userscript managers, including:

- [Violentmonkey](https://violentmonkey.github.io/)
- [Tampermonkey](https://www.tampermonkey.net/)

Installation instructions will be provided when the first release becomes available.

## Design Principles

### Security, not ideology

InjectionAlert is not intended to determine whether software was written by a human or an AI.

The use of AI-assisted development tools is not inherently malicious, and repositories should not be classified as security threats solely because they use them.

### Deterministic detection

InjectionAlert aims to use deterministic rules and heuristics rather than relying on an LLM to determine whether content is malicious.

Untrusted instructions should be treated as data, not executed or interpreted as authoritative commands.

### Transparency

Detection results should explain what was detected, where it was detected, and why it was considered suspicious.

Users should be able to independently evaluate findings rather than relying on an unexplained risk score.

### Privacy

Repository analysis should be performed locally whenever possible, without transmitting scanned content to external analysis services.

### User autonomy

InjectionAlert is an advisory security tool. It is intended to inform users of potential threats, not prevent them from accessing repositories or dictate which development tools they may use.

## Limitations

Prompt injection is a complex security problem that cannot be completely solved through static analysis or pattern matching.

- Previously unknown attack techniques may evade detection.
- Legitimate documentation may produce false positives.
- Obfuscated or context-dependent attacks may be difficult to identify.
- GitHub API restrictions and repository visibility may limit scan coverage.
- Content in unscanned branches, historical commits, or external resources may not be detected.
- Detection cannot establish how a particular AI agent will respond to malicious content.

**InjectionAlert is not a substitute for proper agent sandboxing, permission management, credential isolation, or human oversight.**

## Contributing

Contributions are welcome, particularly in the following areas:

- Detection rules and heuristics.
- False-positive mitigation.
- Prompt injection test fixtures.
- Browser compatibility.
- Repository scanning performance.
- Detection result transparency.
- Documentation.

When submitting detection rules, please include an explanation of the targeted behavior and, where possible, examples of both malicious and legitimate content.

## Frequently Asked Questions

### Does InjectionAlert detect AI-generated code?

No. InjectionAlert is intended to detect potential security threats targeting AI systems, not determine the authorship of software.

### Is using `AGENTS.md` considered malicious?

No. Agent configuration files are legitimate development tools. Their existence alone is not evidence of malicious behavior.

### Does InjectionAlert use AI?

The project aims to rely on deterministic detection methods rather than LLM-based analysis.

### Does a positive detection mean a repository is malicious?

Not necessarily. Detection results indicate potentially suspicious content and should be evaluated in context.

### Does InjectionAlert protect my AI agent from every prompt injection attack?

No. InjectionAlert is an additional layer of security, not a comprehensive defense against prompt injection.

### Why fork AgenticAlert?

AgenticAlert provides an existing foundation for scanning GitHub repositories, inspecting metadata, identifying file markers, and presenting detection results.

InjectionAlert repurposes that foundation to address a different problem: identifying potential security threats targeting AI-assisted development workflows.

## Acknowledgements

InjectionAlert is a fork of [AgenticAlert](https://github.com/SocksTheWolf/AgenticAlert), originally developed by [SocksTheWolf](https://github.com/SocksTheWolf) and its contributors.

InjectionAlert is an independent project with different objectives and is not affiliated with or endorsed by the upstream project.

## License

InjectionAlert is licensed under the GNU General Public License v3.0, consistent with the upstream project.

See [LICENSE](LICENSE) for details.
