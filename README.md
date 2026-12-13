<h1 align="center">ProofGate</h1>

<p align="center">
  <em>ProofGate puts a check in front of Done: it checks the evidence against the facts each saved criterion calls for, reads those facts itself, and hands back the criteria that are still unmet.</em>
</p>

<p align="center">
  <img alt="Atlassian Forge" src="https://img.shields.io/badge/Atlassian-Forge-0052CC">
  <img alt="Jira Cloud" src="https://img.shields.io/badge/Jira-Cloud-0052CC">
  <img alt="Teamwork Graph" src="https://img.shields.io/badge/Atlassian-Teamwork%20Graph-0052CC">
  <img alt="Codegeist 2026" src="https://img.shields.io/badge/Codegeist-2026-6554C0">
</p>

---

## What it does

ProofGate is a Forge app for Jira. Here is what it does.

- **Completion criteria first.** In the ProofGate issue panel, a team saves the criteria a work item must meet, such as "No open blocking work items" or "The latest build linked to this work item succeeded."
- **Evidence from three paths, one check.** Evidence can come from the issue panel, from the ProofGate agent in Rovo, or from a coding agent through Atlassian's MCP server, and every path goes through the same evidence check.
- **Facts read by ProofGate, not taken from the claim.** For each saved criterion, ProofGate reads the facts that criterion calls for: Jira data such as blocking links, sub-tasks and status, read with the app's permissions, and, through Teamwork Graph, the builds and pull requests linked to the work item, read with the permissions of the person who submits evidence. The panel keeps the two apart: "Submitter said (not checked)" versus what ProofGate read. A reported exit code 0 is shown as "(reported; not used to decide)". Each criterion shows Passed, Evidence missing, Contradicted or Could not verify, and Could not verify never counts as a pass.
- **A gate on Done.** Once a Jira admin adds ProofGate's workflow rule to the transition into Done, Jira refuses that transition for a work item with completion criteria until a new check passes or a project admin allows completion with a written reason.
- **Unmet criteria come back.** When a check fails, ProofGate returns the criteria still unmet and what each one needs, for example: "The latest linked build failed. Fix it and let a new build run, then submit again."
- **Proof on the work item.** When a check newly passes every criterion, ProofGate tries to leave a proof comment on the work item.
- **A heads-up before the next task builds on a Done work item (Foundation not proven).** When a work item is blocked by another work item that is already Done, ProofGate looks at what it has on record for that blocker. If there is no pass on the latest attempt for the current criteria, ProofGate warns when a project admin override is on record for those criteria or that attempt failed or could not be verified: a "Foundation not proven" notice appears at the top of the next work item's issue panel, and the task brief an agent asks for starts with the same warning. When the latest attempt for the current criteria passed, it shows no notice. The notice is informational only; it does not block the next work item.
- **An admin page to start fast.** Two buttons create sample work items, one for the Done gate and one for the foundation notice. The page also shows, per project, whether ProofGate has seen its workflow rule at work.

## What is different

A Done gate checks one work item at a time. ProofGate also looks forward. When a person or an AI agent starts a work item that is blocked by a Done work item, meaning they open its ProofGate panel or ask for its task brief, ProofGate checks what it has on record for that blocker. If there is no pass on the latest attempt for the current criteria, ProofGate warns when a project admin override is on record for those criteria or that attempt failed or could not be verified. The warning comes first, where the next person or agent looks: at the top of the issue panel and as the first line of the task brief returned over MCP or in Rovo. ProofGate states only what it has confirmed. When it has no current record, the viewer lacks permission to open the blocker, or the blocker is not Done, it stays quiet instead of guessing.

## Where ProofGate works

| Where | What it does there |
|---|---|
| **Issue panel** | A team saves completion criteria and submits evidence here. Each criterion shows Passed, Evidence missing, Contradicted or Could not verify, and the panel keeps "Submitter said (not checked)" apart from what ProofGate read. When the "Foundation not proven" condition applies, the notice appears at the top. |
| **Rovo agent** | The ProofGate agent in Rovo is one of the three paths for evidence, and every path goes through the same evidence check. The task brief it returns starts with the same warning when the "Foundation not proven" condition applies. |
| **MCP tools** | Two tools exposed through Atlassian's MCP server let a coding agent send evidence through the same check and receive the task brief. Exposing the tools to external MCP clients is a preview feature that an admin has to turn on for each site. |
| **Admin page** | Two buttons create sample work items, one for the Done gate and one for the foundation notice. The page also shows, per project, whether ProofGate has seen its workflow rule at work. |
| **Workflow rule on the transition into Done** | Once a Jira admin adds it, Jira refuses that transition for a work item with completion criteria until a new check passes or a project admin allows completion with a written reason. |
| **Trigger** | When a work item with completion criteria moves into Jira's Done category from another status category without a passing check for the current criteria or a valid project-admin override, it tries to move the work item back to its previous status; this works only when the workflow has a transition back. |

## How it works

1. **Save the criteria.** A team writes the completion criteria for a work item in the ProofGate issue panel.
2. **Submit evidence.** A person, the ProofGate agent in Rovo, or a coding agent over MCP submits evidence for each criterion. All three paths use the same check.
3. **ProofGate reads the facts.** It reads the Jira facts that each criterion calls for and, through Teamwork Graph, checks the builds linked to the work item.
4. **Each criterion gets a result.** Passed, Evidence missing, Contradicted or Could not verify. What is still unmet comes back, with what each criterion needs.
5. **The gate on Done applies.** With the workflow rule on the transition into Done, Jira refuses the transition for a work item with completion criteria until a new check passes or a project admin allows completion with a written reason.
6. **The next task is warned.** If the latest attempt for a Done blocker's current criteria has no pass, and an override is on record for those criteria or the latest attempt failed or could not be verified, the next work item's panel and task brief say so first.

The decision stays in the app's own rules, not in an AI model. Validation and the pass/fail decision are in ProofGate's code; Rovo and MCP carry evidence and return the brief.

### Built on

ProofGate is written in TypeScript with a React UI and runs entirely on Atlassian Forge. It calls no servers outside Atlassian. Its manifest declares an issue panel, an admin page, a workflow validator for the transition into Done, a trigger, a Rovo agent with actions, and two tools exposed through Atlassian's MCP server. Criteria, evidence and check results live in Forge storage. When a work item with completion criteria moves into Jira's Done category from another status category without a passing check for the current criteria or a valid project-admin override, the trigger tries to move it back to its previous status; this works only when the workflow has a transition back. Exposing the tools to external MCP clients is a preview feature that an admin has to turn on for each site.

## What it does not do

- ProofGate does not run your code, tests or builds. For build criteria it reads the status of linked builds, not which commands or tests ran.
- A Passed or Verified result means the submitted evidence met the checks. It does not guarantee that the work is correct, complete or safe.
- Do not rely on ProofGate as the only control for security, safety, legal or compliance decisions.

## Status of the testing

The issue panel path has been tested on the released version. On a development installation, asking the ProofGate agent in Rovo chat for a task brief and submitting evidence through MCP from a Rovo Studio agent have been tested. The Foundation not proven notice appeared in the issue panel and in a Rovo Studio agent's task brief over MCP on a development installation, and the issue panel was checked again on the production installation.

## Privacy and terms

- [Privacy Policy](./PRIVACY.md)
- [Terms of Use](./TERMS.md)

ProofGate keeps its data inside Atlassian: in the app's Forge hosted storage for your site, and in your Jira work items. It makes no requests to servers outside Atlassian, and it does not call AI models itself. If you choose to use Rovo chat or MCP tools, the evidence you send and what ProofGate returns are processed by Atlassian Rovo or by the tool you connected. ProofGate does not sell your data, does not use third-party tracking, advertising or analytics services, and does not use your data to train AI models. The Privacy Policy has the details, including what ProofGate reads and stores, how long, and how to reach the developer.

## About this repository

This repository holds ProofGate's public Privacy Policy and Terms of Use. ProofGate's source code is not in this repository.

## Built for Codegeist 2026

Built for Codegeist 2026, the Atlassian Forge hackathon, in the Apps for Software Teams category, with Teamwork Graph integration. Setup and testing instructions will be included with the Devpost submission.

---

Made by [David Kwon (Oh Young Kwon)](https://github.com/kkwonjubu)
