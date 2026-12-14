# Security

Report suspected vulnerabilities privately. Do not open a public GitHub issue, pull request, or discussion for a suspected vulnerability.

## Reporting

- Public repositories: use GitHub private vulnerability reporting. Open the Security tab on the affected repository and choose Report a vulnerability, or use https://github.com/MorpheusAIs/<repo>/security/advisories/new and replace `<repo>` with the repository name.
- Private repositories, hosted services, or a repository without a Report a vulnerability button: email security@mor.org.
- Admins and owners: GitHub private vulnerability reporting does not allow repository admins, owners or security managers to file a report on their own repositories; this is a platform-level restriction, not a misconfiguration. Preferred path: have a user without admin or security privileges file the report through private vulnerability reporting. Alternative: create a draft security advisory (Security tab, then Advisories, then New draft security advisory). Reserve draft advisories for vulnerabilities in released code.
- Exposed credentials (leaked keys or tokens): report through the same private channels. Rotate the credential first and track the fix privately. Do not publish an advisory or open a public issue that includes the credential value.

Include:

- Affected repo, host, endpoint, version, or commit.
- Impact.
- Steps to reproduce.
- Whether you have already seen it used against the service or network.

Do not include live credentials, customer data, or proof-of-concept traffic against production. Do not test against production with live credentials or customer data, and do not conduct denial of service or social engineering.

## What happens next

We will acknowledge the report and follow up with a fix path. Please give us time to investigate before any public write-up. Valid reports of vulnerabilities in released code become private GitHub security advisories; fixes are prepared on a private branch and the advisory is published when the fix ships. Exposed credentials are tracked privately and are not published as an advisory.

Supported version: latest release on main. Fixes land on dev and are promoted to main.

The [Morpheus bug bounty](https://github.com/MorpheusAIs/Docs/blob/main/Security%20Audit%20Reports/Bug%20Bounty%20Program.md) covers smart contracts only. Reports for other repositories are welcome but are not covered by it.

Known issues: [known-issues registry](https://github.com/MorpheusAIs/Docs/blob/main/Security%20Audit%20Reports/KNOWN_ISSUES.md). Reports that repeat a listed issue are closed with a reference to its ID.

Acknowledgement target: 3 business days.
