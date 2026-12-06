# ProofGate Terms of Use

*Effective date: 2026-12-07 · Last updated: 2026-12-07*
*Address of these terms: https://github.com/kkwonjubu/proofgate/blob/main/TERMS.md*

These terms are between you and KWON OH YOUNG (individual developer) ("we"), the developer of ProofGate. Atlassian is not a party to these terms. Links to these terms and to the ProofGate Privacy Policy appear in ProofGate's setup instructions, just before the install link, and at the bottom of the ProofGate issue panel and admin page; a link to these terms also appears under the button for submitting evidence. By installing or using ProofGate, you agree to these terms. If you install ProofGate for your organization, you confirm that you may accept them on its behalf.

## 1. What ProofGate does
ProofGate is a Jira Cloud app built on Atlassian Forge. For work items that have completion criteria, it checks the evidence submitted against those criteria, against the Jira facts it can read and, for build or pull request criteria, against the results of linked builds and pull requests it can read through Atlassian Teamwork Graph, blocks, or tries to reverse, moving the work item to a status in Jira's Done category until the check passes or a project admin grants an override, and sends back what is still missing.

You may use ProofGate on the Jira Cloud sites where it is installed. What each person can do depends on their Jira permissions: saving completion criteria needs permission to edit the work item, and submitting evidence needs permission to transition it. Granting an override needs project admin permission and permission to add a comment, because ProofGate records the override as a comment by that admin; removing an override needs project admin permission. Using the ProofGate admin page needs Jira admin permission. To check Jira-based criteria, ProofGate reads linked work items and sub-tasks with its own access; the Privacy Policy explains what it shows.

## 2. What ProofGate does not do
- **ProofGate does not run your code, tests or builds.** Its results depend on the evidence that people or agents submit and on the Jira and linked development data it can read. For build criteria, it uses the status of linked builds; it does not inspect which commands or tests ran. A "Verified" or "Passed" result means the submitted evidence met the checks ("Passed" means that some results come only from the submitter's report); neither guarantees that the work is correct, complete or safe.
- ProofGate only checks work items that have completion criteria. If you add ProofGate's validator to a workflow transition, Jira blocks that transition for a work item with completion criteria unless the latest check on the current criteria passed or a project admin override applies. Separately, when a work item with completion criteria reaches a status in Jira's Done category without meeting these conditions, ProofGate tries to move it back; this works only when the workflow has a transition back to the previous status and Jira accepts the move.
- ProofGate runs on Atlassian's platform and within its usage limits. If those limits are reached, or if Atlassian's services are unavailable or change, ProofGate may be slow or fail. If a request to read the stored records ProofGate needs to decide completion fails, ProofGate leaves the work item where it is, and a transition that has ProofGate's validator is blocked. If ProofGate reads a saved criteria record but cannot establish a valid passing check or override from the records it reads (for example, because a record is incomplete or damaged), it can still block the transition or try to move the work item back, as described above.
- Do not rely on ProofGate as the only control for security, safety, legal or compliance decisions.

## 3. Your responsibilities
- You decide the completion criteria and whether to grant an override. A project admin who grants an override is responsible for that decision.
- Do not put secrets or personal data in completion criteria, evidence or override reasons. Before saving submitted evidence, ProofGate masks some well-known secret formats in that evidence, but it cannot detect every secret. It does not mask completion criteria or override reasons.
- Use ProofGate in line with Atlassian's terms for your site and with the law. Do not use it to break into, overload or disrupt any system.

## 4. Other services
ProofGate can be used from Atlassian Rovo and through MCP tools with AI tools you choose to connect. Your use of those services is governed by their own terms, and we are not responsible for how those services handle data on their side. We remain responsible for the data that ProofGate itself processes, as described in the Privacy Policy.

## 5. Your data
How ProofGate stores and uses data is described in the ProofGate Privacy Policy: https://github.com/kkwonjubu/proofgate/blob/main/PRIVACY.md.

## 6. Price and support
There is currently no charge for using ProofGate. Your Jira, Atlassian Rovo and any AI tools you connect may have their own fees, which are separate from ProofGate. We may answer questions sent to the contact below, but we do not promise support, response times or availability.

## 7. No warranty
ProofGate is provided "as is" and "as available". To the extent permitted by law, we make no warranties of any kind, including that ProofGate will be error-free, uninterrupted or fit for a particular purpose.

## 8. Limitation of liability
To the extent permitted by law, we are not liable for any indirect or consequential loss, or for loss of data, work or profits, arising from your use of ProofGate, including decisions made because of a ProofGate result.

## 9. Changes and ending
- We may change these terms. If we change them in a material way, we will publish the updated terms at the address above with a short summary of what changed and a new effective date — before the change applies where we can, or as soon as possible afterwards if a change must be made at once for security or legal reasons. If you do not accept the changed terms, stop using ProofGate and uninstall it.
- We may stop offering ProofGate. If we do, we will post a notice at the address of these terms.
- You can stop using ProofGate at any time by uninstalling it. What happens to stored data after uninstalling is described in the Privacy Policy.

## 10. Contact
kkwonjubu@gmail.com

**2026-12-07 — what changed:** Sections 1 and 2 now say that, for build or pull request criteria, ProofGate also checks the results of linked builds and pull requests it can read through Atlassian Teamwork Graph, and that for build criteria it uses the status of linked builds and does not inspect which commands or tests ran. The opening section now says where links to these terms and to the Privacy Policy appear. Section 1 now also says that using the admin page needs Jira admin permission. Section 2 now tells apart a failed request to read the stored records ProofGate needs to decide completion from records that can be read but do not establish a valid passing check or override.

**2026-12-05 — what changed:** Section 1 now says which Jira permissions each action needs and that ProofGate acts on statuses in Jira's Done category; section 2 explains "Passed", when the workflow validator blocks a transition, when ProofGate tries to move a work item back, and what happens if a request to read the stored records ProofGate needs to decide completion fails; section 6 says "currently"; section 9 explains when changes are published.
