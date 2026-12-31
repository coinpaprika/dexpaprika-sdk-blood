# Security policy

## Reporting a vulnerability

Email support@coinpaprika.com with "Security: dexpaprika-sdk-blood" in the subject. Please don't open a public issue for a vulnerability.

Include what you can of the following:

- the version you use, and your Blood version
- steps to reproduce the problem
- what an attacker could do with it

Don't send API keys or other secrets. If a key was exposed, rotate it in the [console](https://console.dexpaprika.com).

## Supported versions

Fixes go into the latest tag. Older tags don't get separate patches.

Blood itself is pre-alpha. A flaw in the compiler, its `http` package or its TLS backend belongs to [anomalyco/blood](https://github.com/anomalyco/blood).
