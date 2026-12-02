# Security Policy

## Supported versions

Only the latest published release receives security fixes. Pre-release builds are
provided for testing and are not supported for production use.

## Reporting a vulnerability

Please report privately through GitHub:

1. Open the repository's **Security** tab.
2. Choose **Report a vulnerability** to start a private security advisory.

Do not open a public issue for a vulnerability. Do not include subject data,
credentials, or third-party confidential information in the report.

Include, when possible:

- affected version and build file name;
- Windows version;
- a description of the impact and the attack surface (installer, update channel,
  file parsing, project files, local data storage);
- reproduction steps or a proof of concept using synthetic data;
- any suggested mitigation.

## Scope

In scope:

- installer and update channel integrity;
- parsing of recording, scoring, annotation, and `.sl` project files;
- local data handling and any unexpected network access;
- privilege boundaries of the desktop application.

Out of scope:

- issues requiring a already-compromised machine or administrator privileges;
- social engineering;
- vulnerabilities in third-party dependencies that are already fixed upstream
  (report them upstream as well);
- clinical claims — TrueHRV is a research tool, not a medical device.

## Disclosure

We aim to acknowledge a report within 7 days and to coordinate disclosure after a fix
is available. Credit is given in the release notes unless the reporter prefers
anonymity.
