# ProofGate Privacy Policy

*Effective date: 2026-12-05 · Last updated: 2026-12-05*
*Address of this policy: https://github.com/kkwonjubu/proofgate/blob/main/PRIVACY.md*

ProofGate is a Jira Cloud app built on Atlassian Forge by KWON OH YOUNG (individual developer). This policy explains what ProofGate stores, where, who it may reach, for how long, and what you can do about it.

## Who is responsible
KWON OH YOUNG (individual developer) — not Atlassian — is responsible for the privacy, security and integrity of the end-user data that ProofGate processes. Atlassian hosts ProofGate on its Forge platform.

## Personal data
- **ProofGate does not collect account details separately.** It uses the signed-in person's Atlassian account only while handling a request, for example to check their permissions. It does not copy Atlassian account IDs, names or email addresses into fields of its own storage or into the work item property it writes. It does not use third-party tracking, advertising or analytics services.
- **ProofGate does not remove personal data from text that people type.** Completion criteria, submitted evidence and override reasons are stored as entered, apart from tidied spacing and the secret masking described below. If someone types a name, an email address or other personal details there, ProofGate stores that text and may show it in its Jira comments. Please do not enter personal data or secrets in these fields.

## What ProofGate stores
ProofGate keeps its data inside Atlassian: in the app's Forge hosted storage for your site, and in your Jira work items.

**In Forge hosted storage**, for each work item that has completion criteria:
- the completion criteria you save, their version and when they were last changed;
- evidence submitted from the issue panel, Rovo chat or MCP tools: the command, its exit code, the output excerpt the submitter provides, links and notes about what was not verified. Before saving, ProofGate masks some well-known secret formats in this evidence, such as common API token formats and `key=value` passwords. It cannot detect every secret;
- check results, including the Jira facts ProofGate read for the check (for example, the status of a blocking work item);
- project admin overrides: the written reason, the criteria version, the time and a reference to the Jira comment about the override.

For the ProofGate admin page it also stores project keys, status IDs or names, work item keys and times of what it has seen, and a record of the sample work items it created.

**In Jira**, visible to people who can see the work item:
- comments ProofGate posts when a check passes, when it moves a work item back, and after two failed checks in a row;
- when a project admin grants an override, a comment posted as that admin that includes the reason; when an override is removed, a comment posted as the admin who removed it, saying that verified evidence is needed again;
- a work item property (`proofgate-proof`) summarising the passing check.

**Logs:** ProofGate writes operational log lines with technical details such as work item IDs and check results. They are written not to include account IDs, evidence text or override reasons. Depending on your site's settings, Atlassian may share app logs with the developer for troubleshooting; site admins can turn this sharing off.

## Where the data is stored
- All data ProofGate keeps in Forge hosted storage is in scope for data residency. Atlassian's Forge hosted storage follows your site's data residency: if your organization has pinned Jira to a location (for example the EU, the USA, Australia or South Korea), Forge hosts this data in that location too. If Jira is not pinned (the "Global" setting), the data is hosted in regions chosen by Atlassian and may be moved between them.
- ProofGate's Jira comments and work item property are part of your Jira data and are stored wherever your Jira data is stored.
- Forge aims to run ProofGate's code in the same location as your Jira site, but may sometimes run it elsewhere.
- This section does not cover app logs or AI tools you connect yourself. See Atlassian's documentation on Forge data residency: https://developer.atlassian.com/platform/forge/data-residency/

## How the data is used
Only to run ProofGate: to check completion criteria, show the results in Jira, block or allow completion, and send back what is still missing. ProofGate does not sell your data, does not share it with third parties except as described in the next section when you choose to use Rovo or MCP tools, and does not use it to train AI models.

## AI features and where the data goes
- ProofGate does not call AI models itself. Its checks are fixed rules, and it makes no requests to servers outside Atlassian.
- ProofGate can also be used from **Rovo chat** (the ProofGate agent) and through **MCP tools** for coding agents. If you choose to use these, the evidence you send and what ProofGate returns are processed by Atlassian Rovo or by the AI tool or agent you connected through Atlassian's MCP server. What ProofGate returns includes the completion criteria, check results, what is still missing, and context it gathers from Jira for that work item: parent and linked work items, earlier checks, short excerpts of recent comments, and titles and addresses of linked pages, limited to what the person using it can see. Please check the policies of Atlassian Rovo and of the AI tool you connect for how they handle this data.
- You can use ProofGate without Rovo or MCP: the issue panel works on its own.

## Retention and deletion
| Data | How long it is kept | How it can be changed or removed |
|---|---|---|
| Criteria, evidence, check results, overrides and admin-page records in Forge hosted storage | While ProofGate is installed | Completion criteria can be changed in the ProofGate panel. A project admin can remove an override. Submitted evidence and check results cannot be edited; new submissions are added as new records. ProofGate has no button to delete all of its stored data. After ProofGate is uninstalled, Atlassian retains this storage for 28 days and then deletes it under Atlassian's retention rules. |
| ProofGate's Jira comments and the `proofgate-proof` work item property | Until someone deletes them | People with the right Jira permissions can edit or delete them. Uninstalling ProofGate does not remove them. |
| App logs | Under Atlassian's rules for app logs | Site admins can turn off sharing app logs with the developer. |
| Data processed by Rovo or an AI tool you connected | Under that service's rules | See that service's policy. |

## Your choices and requests
- **What you can do yourself:** change completion criteria in the ProofGate panel; as a project admin, remove an override; delete ProofGate's Jira comments; as a site admin, turn off log sharing or uninstall ProofGate.
- **What you can ask us:** to explain what ProofGate stores about your work, or to help you access, correct or delete it. Contact us at kkwonjubu@gmail.com.
- **What we can and cannot do:** ProofGate has no built-in feature that lets the developer directly browse or delete the data stored on your site. We will explain what is stored and how it can be removed, and tell you honestly what we cannot do. We do not promise that every copy is deleted immediately.

## Contact
kkwonjubu@gmail.com

## Changes
If we make a material change to this policy — for example to what ProofGate stores, why, who receives it, how long it is kept, or your choices — we will, before the change applies, publish the updated policy at this address with a short summary of what changed and a new effective date, and update ProofGate's privacy information in the Atlassian developer console.
