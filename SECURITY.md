# Security Policy 🚨

The `Proyecto 26` team and community take security bugs seriously. We welcome good-faith security research, and we appreciate your efforts to disclose your findings responsibly.

This file is the default for every repository in the [`proyecto26`](https://github.com/proyecto26) organization. If the affected repository has its own `SECURITY.md`, follow that file first.

## Reporting a Vulnerability 🐞

Please report suspected vulnerabilities **privately**, through one of these channels:

1. **Email:** [security@proyecto26.com](mailto:security@proyecto26.com). This channel works for every project.
2. **GitHub private vulnerability reporting:** if the affected repository shows a **Report a vulnerability** button under its **Security** tab, you can use it.
3. **Tidelift:** some of our projects are covered by Tidelift. If the README of the affected project says so, you can also use the [Tidelift security contact](https://tidelift.com/security). We remain responsible for the fix and for the timeframes below.

Please do not report vulnerabilities through public issues, pull requests, discussions, Discord or social media, because that could expose users before a fix is available.

- Reports are accepted in English.
- You may report anonymously, although that can limit the follow-up that is possible.
- Do not include secrets, credentials or other people's personal data in the report. If you need to share sensitive information, ask in your first message for a secure way to send it.
- We treat the details of your report as confidential and share them only with the people who need them to fix the problem. The only other disclosures are the ones described under Coordinated Disclosure.

### What to Include

As far as possible:

- The affected project, version, commit or URL.
- A clear description of the vulnerability and its potential impact.
- Step-by-step instructions or a minimal proof of concept to reproduce it.
- The environment in which you found it (operating system, runtime, configuration).
- Any suggested mitigation or fix.
- How you wish to be credited, or that you wish to remain anonymous, and whether and when you plan to publish your findings.

Reports do not need to be perfect. We will ask if we need more information.

## Scope 🎯

**In scope**

- Open source projects maintained under the `proyecto26` GitHub organization, including their released packages, plugins and templates.
- Websites, applications, APIs and services that Proyecto 26 itself operates and controls.
- Infrastructure and accounts that Proyecto 26 controls and that could affect the security of the projects and services above, such as build pipelines and package-registry publishing.

**Out of scope**

- Systems that belong to or are controlled by clients of Proyecto 26. Please report those to their owner.
- Third-party services and platforms that we use. Please report those to the provider.
- Vulnerabilities in third-party libraries that our projects depend on, unless the way we use the library creates the weakness. Please report those to the upstream project.
- Reports that are not about security (feature requests, ordinary bugs, support questions). Please use the normal issue tracker of the project.
- Unvalidated output of automated scanners, and theoretical weaknesses with no demonstrated or realistic impact.

## What to Expect ⏱️

Proyecto 26 is a small team and does not have 24x7 coverage. Reports are monitored on business days and on a best-effort basis outside them.

| Step | Timeframe |
|---|---|
| Acknowledge your report | Within 3 business days of receipt |
| Initial assessment, with a first severity rating | Within 10 business days of receipt |
| Fix for a confirmed vulnerability, from confirmation | Critical 7 days; High 30 days; Medium 90 days; Low in the next planned release, or accepted with a recorded reason |
| Coordinated public disclosure | Target of 90 days from the report |

After the initial assessment we will keep you informed of progress and tell you when the fix is released. If we decline a report, we will explain why. Where a fix depends on an upstream project or another party, we will tell you and apply the available mitigations within the fix timeframes above.

A fix timeframe can be exceeded only as an exception that is approved and recorded with its reason, and we will tell you if that happens. Changing the disclosure date, as described below, does not change the fix timeframes.

## Coordinated Disclosure 📢

- Please keep the details confidential until the earliest of: (a) our publication of a security advisory or release note for the fix, (b) the coordinated disclosure date, which is a target of 90 days from your report, or (c) another date that we agree with you in writing.
- The date can be shortened by agreement when a fix is ready, or extended by agreement when the fix is complex or depends on a third party. If a vulnerability is already being actively exploited, we will coordinate with you to disclose sooner.
- When a fix is released we publish a security advisory or release note with the affected versions, the fixed version and mitigation guidance. Where a public vulnerability identifier is appropriate, we request one.
- Where a vulnerability also affects other projects, vendors or clients, we inform them before publication, in a way that limits early exposure.
- Where a vulnerability affects personal data, or the data or systems of a client, we notify the affected clients and individuals as the law and our agreements require.

## Safe Harbor 🛡️

We will not pursue legal action against, or ask law enforcement to investigate, anyone who researches and reports a vulnerability in good faith and in line with this policy. Research is in good faith when you:

- Report promptly and privately, as described above.
- Make every reasonable effort to avoid privacy violations, destruction of data, and interruption or degradation of services.
- Access only the minimum data needed to demonstrate the vulnerability, and stop and report as soon as it is confirmed.
- Use the vulnerability only to demonstrate and report it, and do not disclose it before the date described under Coordinated Disclosure.
- Otherwise comply with this policy and with applicable laws.

This commitment covers only the systems and projects of Proyecto 26. We cannot authorize testing of systems that belong to clients, vendors or other third parties, and we cannot bind them. If a third party takes action against you for research that you carried out in good faith under this policy, we will confirm, at your request, that your research was within this policy. This statement is not legal advice and does not grant permission to break the law.

### Not Permitted

The following are outside the safe harbor:

- Denial-of-service attacks, resource exhaustion, flooding, spamming, or any test that could degrade or interrupt a service or its users.
- Social engineering or phishing of Proyecto 26, its contractors, clients, sponsors or community members.
- Accessing, modifying, copying, keeping or destroying data that belongs to other people. If you come across personal data by accident, stop, do not keep or disclose it, and report it.
- Attempts to gain persistent access, to pivot to other systems, or to escalate beyond what is needed to demonstrate the issue.
- Physical attacks, and attacks on the accounts or devices of the people who work with Proyecto 26.
- Testing client-controlled systems or third-party services without the owner's permission.
- Public disclosure, or disclosure to third parties, before the date described under Coordinated Disclosure.
- Demanding payment or any other benefit as a condition of reporting or of withholding a vulnerability.

## Recognition 🙌

- Proyecto 26 does not run a bug bounty and does not pay for vulnerability reports.
- With your consent, we credit you by name or handle in the security advisory or release notes. If you prefer to stay anonymous, we respect that.
- Duplicate reports are credited to the first reporter who gave enough information to act on.

## Comments on this Policy ✍

If you have suggestions on how this process could be improved, please submit a pull request.

## Security Is Everyone's Responsibility 🌐

Thank you for making the world a better place for everyone! 🙏
