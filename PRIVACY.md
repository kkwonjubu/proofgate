# ProofGate Privacy Policy

*Effective date: 2026-12-06 · Last updated: 2026-12-06*
*Address of this policy: https://github.com/kkwonjubu/proofgate/blob/main/PRIVACY.md*

ProofGate is a Jira Cloud app built on Atlassian Forge by KWON OH YOUNG (individual developer). This policy explains what ProofGate reads and stores, where, who it may reach, for how long, and what you can do about it.

## Who is responsible
KWON OH YOUNG (individual developer) — not Atlassian — is responsible for the privacy, security and integrity of the end-user data that ProofGate processes. Atlassian hosts ProofGate on its Forge platform.

## Personal data
- **ProofGate does not collect account details separately.** It uses the signed-in person's Atlassian account only while handling a request, for example to check their permissions. It does not copy Atlassian account IDs, names or email addresses into fields of its own storage or into the work item property it writes. If an installation still has records from an older version of ProofGate that included account IDs, a Jira admin can remove those IDs from the records it finds with a button on the ProofGate admin page. ProofGate does not use third-party tracking, advertising or analytics services.
- **ProofGate does not remove personal data from text that people type.** Completion criteria, submitted evidence and override reasons are stored as entered, apart from tidied spacing and the secret masking of submitted evidence described below. If someone types a name, an email address or other personal details there, ProofGate stores that text and may show parts of it in its Jira comments and in the work item property it writes. Please do not enter personal data or secrets in these fields.

## What ProofGate reads
ProofGate reads Jira data only when it needs it. The table below describes what it reads from Jira and why. It also reads its own stored records, such as the criteria, earlier checks and overrides.

| What | When | Why |
|---|---|---|
| The work item's summary, status, parent, linked work items and sub-tasks | When a check runs, when the status of a work item with criteria changes (to see whether it is now in Jira's Done category), when the panel asks for context, and when Rovo or MCP asks for the work item's brief | To check Jira-based criteria, to decide whether completion is allowed, and to show context |
| Short excerpts of the most recent comments, and the work item's links to Confluence pages (title and address only) | When the ProofGate panel is opened, even on a work item without criteria, and when Rovo or MCP asks for the brief | To show context. ProofGate does not open the Confluence pages |
| Your permissions on the work item or project, and whether you are a Jira admin | When you open the ProofGate panel, save criteria, submit evidence, or grant or remove an override; whether you are a Jira admin, each time you use the ProofGate admin page | To check that you are allowed to do it and which actions to show |
| Up to 50 projects you can see, and the names of statuses ProofGate has seen | When a Jira admin opens the ProofGate admin page | To show, for each project, whether ProofGate has seen its Done gate working |
| Whether you can see a project, the project's work item types, and the site's issue link types | When a Jira admin selects **Create sample work items**; link types also when you save completion criteria that ProofGate checks against Jira | To check that you can see the project, to create the sample work items and their link, and to recognise blocking links in Jira-based checks |
| Whether you can see each work item named in ProofGate's stored admin-page records (the sample work items it created, and work items it moved back or tried to move back) | When a Jira admin opens the ProofGate admin page, when the page is shown again after **Create sample work items**, and when an admin selects **Create sample work items** in a project that already has them | To show a work item's key only to an admin who can see that work item; otherwise the page leaves the key out |
| The work item's available transitions | When ProofGate tries to move a work item back | To find the way back to the previous status |
| ProofGate's own work item property (`proofgate-proof`) | Before it writes a new proof record | To update its record |

Context from Jira (parent, links, comments and linked pages) is read with the permissions of the person using ProofGate. To check Jira-based criteria, ProofGate reads linked work items and sub-tasks with the app's own access, so items the submitter cannot see still count toward the result; the check result names only items in the same project that the submitter can see and counts the others.

## What ProofGate stores
ProofGate keeps its data inside Atlassian: in the app's Forge hosted storage for your site, and in your Jira work items.

**In Forge hosted storage**, for each work item that has completion criteria:
- the completion criteria you save, their version and when they were last changed;
- evidence submitted from the issue panel, Rovo chat or MCP tools: the command, its exit code, the output excerpt the submitter provides, links and notes about what was not verified. Before saving, ProofGate masks some well-known secret formats in this evidence text, such as common API token formats and `key=value` passwords. It cannot detect every secret, and it does not mask completion criteria or override reasons;
- check results, including the Jira facts ProofGate read for the check (for example, whether a blocking work item is still open). Results can quote parts of the submitted evidence, after masking: when a command criterion passes, the reported command (up to 120 characters); when a check fails, for example the submitter's note about what was not verified (up to 200 characters);
- project admin overrides: the written reason, the criteria version, the time and a reference to the Jira comment about the override.

For the ProofGate admin page it also stores project keys, status IDs or names, work item keys and times of what it has seen, and a record of the sample work items it created.

**In Jira**, visible to people who can see the work item:
- comments ProofGate posts when a check passes, when it moves a work item back or cannot move it back, and after two failed checks in a row. The comment for a passing check may include the reported command (up to 120 characters, after masking). The comment after two failed checks lists the unmet completion criteria as written and the reasons, which can quote submitted evidence (up to 200 characters, after masking). Because anyone who can see the work item can read it, this comment does not name the linked work items that ProofGate reads from Jira; it gives their number or a general description instead. This does not change the criteria text or the quoted evidence, so a work item that someone typed there can still appear;
- when a project admin grants an override, a comment posted as that admin that includes the reason; when an override is removed, a comment posted as the admin who removed it, saying that verified evidence is needed again;
- a work item property (`proofgate-proof`) summarising the passing check, which may include the reported command (up to 120 characters, after masking);
- when a Jira admin selects **Create sample work items** on the ProofGate admin page, two sample work items and, where possible, a blocking link between them, created as that admin.

**Logs:** ProofGate writes operational log lines with technical details such as work item keys, transitions and status names, check results and error messages. They are written not to include account IDs, evidence text or override reasons. Depending on your site's settings, Atlassian may share app logs with the developer for troubleshooting; where log sharing is available, site admins can turn it off.

## Where the data is stored
- Data that ProofGate keeps in Forge's persistent hosted storage is in scope for data residency. In the locations Atlassian supports, Forge hosts this data in the location your organization has pinned Jira to (for example the EU, the USA, Australia or South Korea). If Jira is not pinned (the "Global" setting), the data is hosted in regions chosen by Atlassian and may be moved between them.
- ProofGate's Jira comments, work item property and sample work items are part of your Jira data and are stored wherever your Jira data is stored.
- Forge aims to run ProofGate's code in the same location as your Jira site, but may sometimes run it elsewhere.
- This section does not cover app logs or AI tools you connect yourself. See Atlassian's documentation on Forge data residency: https://developer.atlassian.com/platform/forge/data-residency/

## How the data is used
Only to run ProofGate: to check completion criteria, show the results in Jira, block or allow completion, send back what is still missing, and show Jira admins whether ProofGate has seen the Done gate working in each project, with summary numbers for the whole site (for example, how often the first attempt passed, shown for each entry point — issue panel, Rovo chat or MCP — and the total number of times work items were moved back). ProofGate does not sell your data, does not share it with third parties except as described in the next section when you choose to use Rovo or MCP tools, and does not use it to train AI models.

## AI features and where the data goes
- ProofGate does not call AI models itself. Its checks are fixed rules, and it makes no requests to servers outside Atlassian.
- ProofGate can also be used from **Rovo chat** (the ProofGate agent) and through **MCP tools** for coding agents. If you choose to use these, the evidence you send and what ProofGate returns are processed by Atlassian Rovo or by the AI tool or agent you connected through Atlassian's MCP server. What ProofGate returns includes the completion criteria, check results, earlier checks from ProofGate's own storage (which name only the linked work items the submitter could see when they were saved), what is still missing, and context it gathers from Jira for that work item with the permissions of the person using it: parent and linked work items, short excerpts of recent comments, and titles and addresses of up to five Confluence pages linked to the work item in Jira (ProofGate does not open those pages). Rovo or MCP can ask for this context even for a work item without completion criteria. Please check the policies of Atlassian Rovo and of the AI tool you connect for how they handle this data.
- You can use ProofGate without Rovo or MCP: the issue panel works on its own.

## Retention and deletion
| Data | How long it is kept | How it can be changed or removed |
|---|---|---|
| Criteria, evidence, check results, overrides and admin-page records in Forge hosted storage | While ProofGate is installed | Completion criteria can be changed in the ProofGate panel, but an empty list cannot be saved, so criteria cannot be removed from a work item entirely. A project admin can remove an override. Submitted evidence and check results cannot be edited; new submissions are added as new records. ProofGate has no button to delete all of its stored data. After ProofGate is uninstalled, Atlassian retains this storage for 28 days and then deletes it under Atlassian's retention rules (see https://developer.atlassian.com/platform/forge/storage-reference/). |
| ProofGate's Jira comments, the `proofgate-proof` work item property and the sample work items | Until someone deletes them | People with the right Jira permissions can edit or delete the comments and the sample work items in Jira. The work item property can be changed or removed through the Jira REST API (issue properties) by people with the Jira permissions it requires, such as permission to browse the project and edit the work item, and any issue security level that applies. Uninstalling ProofGate does not remove any of these. |
| App logs | Under Atlassian's rules for app logs. The developer console shows shared logs for up to 30 days; this is a viewing window, not a deletion date. | Where log sharing is available, site admins can turn off sharing app logs with the developer. This stops sharing; it does not delete the logs. |
| Data processed by Rovo or an AI tool you connected | Under that service's rules | See that service's policy. |

## Your choices and requests
- **What you can do yourself:** change completion criteria in the ProofGate panel; as a project admin, remove an override; delete ProofGate's Jira comments; as a site admin, turn off log sharing where it is available, or uninstall ProofGate.
- **What you can ask us:** to explain what ProofGate stores about your work, or to help you access, correct or delete it. Contact us at kkwonjubu@gmail.com.
- **What we can and cannot do:** ProofGate has no built-in feature that lets the developer directly browse or delete the data stored on your site. We will explain what is stored and how it can be removed, and tell you honestly what we cannot do. We do not promise that every copy is deleted immediately.

## Contact
kkwonjubu@gmail.com

## Changes
If we make a material change to this policy — for example to what ProofGate reads or stores, why, who receives it, how long it is kept, or your choices — we will publish the updated policy at this address with a short summary of what changed and a new effective date. We will do this before the change applies where we can; if a change must be made at once for security or legal reasons, we will do it as soon as possible afterwards. If the change affects how ProofGate handles personal data, we will also update ProofGate's privacy information in the Atlassian developer console.

**2026-12-06 — what changed:** ProofGate now checks that you are a Jira admin each time you use its admin page. It also checks that you can see a project before it creates sample work items there, and that you can see each work item named in its stored admin-page records before it shows that work item's key. The table in "What ProofGate reads" now lists these checks. The comment ProofGate posts after two failed checks in a row no longer names the linked work items that ProofGate reads from Jira; it gives their number or a general description instead.

**2026-12-05 — what changed:** This update describes more precisely what ProofGate reads and when, which Jira permissions it checks, how check results and earlier checks name linked work items, which parts of submitted evidence can appear in check results, in the proof comment, in the comment after two failed checks and in the work item property, what the admin page and the sample button do, and how log sharing and the 28-day retention work.
