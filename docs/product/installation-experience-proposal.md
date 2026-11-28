# One Pigboard app for the first project and the next

**Joint design review · 28 November 2026 · Proposed experience.** The customer runs the same guided app to install Pigboard, add projects, change settings and see what needs attention. They enter each project’s choices once. Pigboard derives the provider changes, applies the ones the customer has authorized and shows who can finish the rest. Preparing a project leaves delivery off for that project. [Product direction](https://scubapig.atlassian.net/browse/PGB-95?focusedCommentId=11871) · [Self-hosting decision](https://scubapig.atlassian.net/browse/PGB-95?focusedCommentId=11872)

## First installation

**Start locally.** The operator obtains the pinned Pigboard release from the customer’s approved software source, starts its proposed guided setup tool on a workstation and chooses **New installation**. They select a customer-private, versioned configuration location accessible to the next operator, for example the platform repository. The app opens the screen below. Scuba Pig distributes the tool. The customer runs it without a Scuba Pig account, network service or vendor access to the installation.


```text
Set up your first project                                  Delivery off
AWS       Choose AWS profile and region                   [Prepare AWS or ask platform]
Jira      Choose site and project                         [Connect or ask admin]
Cursor    Choose team and environment                     [Connect or ask admin]
Project   APP · payments repo · AI-App-1                  [Edit choices]
Workflow  Suggested Jira stages, worker roles and owners  [Review matches]

[Preview setup]    Then review the changes and choose [Prepare with delivery off]
```

**Prepare AWS** shows the bootstrap plan even in an empty target account. Platform signs in to its customer AWS profile, verifies account and region, and reviews the pinned package, cost and grants. Platform creates or selects the versioned artifact bucket, customer secret references and required roles. The local tool can generate the same package, template and parameters for an existing infrastructure pipeline, or guide its authorized deployer through AWS. The customer uploads the exact asset and deploys the manager disabled. The operator binds the actual stack to the approved package, initializes its State once and completes the manager’s disabled bootstrap. The private receipt records the original resources and operation. A failed or uncertain bootstrap reopens that operation. This is the first cloud deployment. The configuration app needs no server of its own.

The sponsor supplies the Jira project, allowed repository and workstream. The app offers accessible choices and derives the issue types, stages, actors and three worker routes for implementation, review and QA. The Jira admin confirms native workflow and board mappings, including any ambiguous matches. One person can finish all connections if they hold the permissions. Otherwise **Ask admin** creates a handoff naming the private config location, its revision, the one step and the evidence destination. The admin opens that revision in their own copy of the pinned tool or completes the provider step and returns its receipt. Each authenticates with their own account. Access comes from the customer’s repository, evidence store and provider permissions.

After **Preview setup**, the same screen lists what will be created, reused or changed, which owner must act, and any shared-resource effect or cost requiring approval. **Prepare with delivery off** saves the approved settings and starts eligible work: reuse the bound AWS installation or finish its pending bootstrap, configure the scoped Jira rules, and prepare the disabled Cursor automations and skills. Every row shows its observed state and next action. **Prepared · delivery off** requires current checks on all required controls and configuration. Hidden credentials and untested end-to-end delivery carry their own evidence labels. The pilot owner can later open **Review activation**, inspect the release and worker acceptance evidence, and authorize an explicit scope. Preparation never schedules work or sends a test webhook.

## Add another project

```text
Projects / Add project                                    New project off
Installation  Company AWS · existing manager and State    ✓ Reuse
Connections   Same Jira site and Cursor team              ✓ Recheck grants
Project       OPS · operations repo · AI-Ops-1            [Choose project and repo]
Workflow      5 mappings reused · 2 need confirmation     [Review differences]
Access        OPS rule setup needs Jira admin             [Ask Jira admin]

[Preview OPS changes]    Then, where supported, [Prepare OPS with delivery off]
```

On a return visit, the same or a different operator starts the tool, opens the customer’s existing configuration and selects **Add project** and enters only the new project’s choices. The app tests each grant against OPS and its repository. A valid APP grant may cover only APP. An expired grant prompts its owner to reconnect. Missing permissions produce a request naming the specific project and action. The app reuses a matching verified environment, skills Build and AWS installation. Newly created Jira rules need their own hidden sender binding. Reuse of a shared rule, workspace link or Build requires checking its real scope and effect on APP first.

**Today’s limiting step:** the current manager can preview a multi-project configuration, but its configure operation rejects a change in installed project scope. With that package, preview ends at **OPS saved as draft · manager cannot add this project**. Apply stays unavailable before any provider change. APP keeps its existing configuration, admission state and controls. There is no replacement stack. The target experience needs a supported same-installation scope update that preserves state and a verified way to keep OPS ineligible at both the manager and every worker trigger, even if APP is live. If the only available change would affect APP, preview names that impact and requires separate approval. No safe isolation means OPS remains a draft. [Current configuration](../configuration.md) · [Manager lifecycle](../manager-installation.md)

## Who can grant what

| Service | What the customer does once for an approved scope | What the app can prepare or verify |
|---|---|---|
| AWS | Platform signs in or uses its existing pipeline. It approves a pinned template and passes a least-privilege CloudFormation service role trusted by AWS. The person attaching it needs permission to pass that role. Later stack operators can exercise the attached role through updates, so platform controls stack changes. | The local tool uses the customer’s selected AWS profiles. A pipeline uses a customer-authorized deployment identity. Customer-approved operations use separate deployer and operator authority for the manager. The existing packager emits the template and versioned asset manifest. Bind and bootstrap verify the actual manager resources and keep admission off. The guided local bootstrap experience is proposed. [AWS service roles](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-iam-servicerole.html) · [Manager installation](../manager-installation.md) |
| Jira Cloud | An authorized user connects the site for supported project reads. Rule administration is a separate capability. The admin can follow the app-generated settings in Jira or use an independently authorized customer admin job. Project admin rights are subject to site policy. | Rule Management supports creating a scoped rule disabled, reading it by UUID, updating it, enabling/disabling it and deleting a disabled rule. Forge and OAuth2 apps cannot use those endpoints. A customer-owned script can use authorized account-token authentication. Pigboard never collects a personal token or exports a browser session. The admin or job returns scoped receipts. Readback can confirm the actual board filter, rules, scope and disabled state. Copied/imported hidden web-request values must be rebound. A masked header cannot prove delivery. [Rule API](https://developer.atlassian.com/cloud/automation/rest/api-group-rule-management/) · [Authentication](https://developer.atlassian.com/cloud/automation/security/authentication/) · [Cloud-app token guidance](https://developer.atlassian.com/cloud/jira/platform/basic-auth-for-rest-apis/) · [Hidden values](https://support.atlassian.com/cloud-automation/docs/jira-automation-actions/#Hidden-values) |
| Cursor and Bitbucket | Developer Tools authorizes the customer’s provisioning job for the intended Cursor team. The Bitbucket workspace admin installs the integration where needed and the Cursor team admin links it. Personal OAuth and workspace linking serve different purposes. Each workflow’s repository access and PR identity still need verification. | The documented Terraform resource supports team-admin-managed, service-account-run webhook automations with an environment, prompt, model and `enabled=false`. Authenticate the provider with the team service-account key and leave `team_id` unset. The ordinary automation REST update only changes the model. The Cursor admin generates the webhook auth header after save and binds it privately with the Jira admin. The Terraform schema has no documented sender-key output. A Cursor team links one Bitbucket workspace. A different workspace on project two requires an owner decision. [Automations](https://cursor.com/docs/cloud-agent/automations#service-accounts-for-automations) · [Provider schema](https://github.com/cursor/terraform-provider-cursor/blob/v0.9.1/docs/resources/platform_workflow.md) · [Webhook header](https://cursor.com/docs/cloud-agent/automations#webhook-triggers) · [Bitbucket](https://cursor.com/docs/integrations/bitbucket) |

**Cursor Build selection.** First read the environment’s active Build ID and compare it with the successful install receipt for the approved Pigboard revision. A default image, a successful unselected Build and a selected matching Build are three different results. Cursor’s public API can start and inspect Builds. A team service-account Build request requires an own-team key with agent scope and unrestricted repository scope. If that grant is unsuitable, the admin prepares the Build in Cursor. Use a dedicated environment or an explicitly requested draft where selection must wait. Saving changes to a shared environment or its secrets can itself start a Build, and successful non-draft Builds can become active. Preview those effects before touching anything shared. The documented dashboard can activate a draft. The app then reads back the selection. Public REST promotion on this route remains unverified. Selecting a Build and enabling delivery are separate actions. [Build API](https://cursor.com/docs/cloud-agent/api/endpoints#start-an-environment-build) · [Build management](https://cursor.com/docs/cloud-agent/builds)

## What persists and how the next operator resumes

The customer keeps one versioned desired configuration in the private location selected at setup. The UI and an authorized pipeline or agent read and submit changes against the same approved revision. A saved draft is a candidate revision. It does not replace the applied revision. The existing manager config, IaC inputs and worker prompts are generated from it. A short excerpt illustrates the choices. Physical provider IDs returned by deployment go into receipts.

```yaml
# Illustrative app data, prior to generation of the manager's current config.
installation: company-eu
project: {jira_id: "10017", key: APP, repository: payments, workstream: AI-App-1}
connections: {jira: company-site, cursor: engineering-team}
desired_delivery: disabled
```

Credentials remain in customer-controlled secret stores and provider accounts. The app stores references. Customer repository approvals and separately verified provider identities govern who can edit a project, approve an apply, administer a provider, stop work or authorize activation. A project editor’s choices cannot broaden the delegated credentials or another project’s scope. Customer-run adapters execute only approved changes. Each owner publishes a sanitized receipt in customer-private durable storage, keyed by installation, config revision and step, with resource identity and observation time. Local sessions and pipelines reopen those same receipts. A private pointer in the config location tells a successor where to find them. A laptop-only result is labelled awaiting handoff. A dated owner observation, a current read and a missing result appear distinctly in both the screen and its structured output. The private handoff report is a view of those records.

> **Example after partial setup** · APP · Delivery held
>
> **AWS** verified 28 Nov, 10:20 UTC. Original stack bound, admission off.
>
> **Jira** admin receipt at 10:23 UTC. Three APP rules disabled. Sender binding untested.
>
> **Cursor** active Build unverified. **Developer Tools → Inspect Build**.
>
> The next operator opens the shared configuration in their own copy of the app, follows the Cursor row, then selects **Recheck**. A missing response to a Build request calls for listing the existing Builds before anyone requests another.

A fresh read of a confirmed resource avoids reinstalling it. A definite failure can be corrected by its owner. An ambiguous write stays pending against its original operation until the provider outcome is known. A changed configuration requires a new preview. Concurrent or stale approvals cannot overwrite newer work. If another provider step depends on the failed one, the app holds it and keeps independent results.

The same project page shows health, outstanding attempts and worker activity separately. An emergency stop fences admission and asks each owner to disable the affected routes. A whole-installation stop stays partial while an earlier enable could still land or worker activity is unknown. Recheck after earlier writes settle, disable again where needed, and verify before confirming stop. Resume requires fresh evidence and separate approval. An update previews compatibility and shared effects. Removal previews owned resources, shared resources to preserve and retained State, evidence and costs. Current lifecycle packages have bounded manager upgrade/removal paths. Cross-provider coordination is proposed. [Current lifecycle procedures](../manager-installation.md) · [Health](../manager-health.md)

## Decision and evidence

**Local tool or customer-hosted UI?** A guided local application is sufficient for both screens if each authorized operator can run the pinned release and access the same private configuration and receipts. It adds no permanent configuration service. It does require distributing the tool and handing off durable evidence. A persistent UI in the customer’s own account would give administrators one browser address and shared session-independent status. It would also require hosting, identity integration, patching and an on-call owner. Consider that option if customer policy prevents local execution or repeated handoffs prove difficult. Both options use the same configuration and provider boundaries.

**For Daniel and the director.** Does the local guided experience satisfy “one place to configure Pigboard,” with a customer-hosted UI reserved for a demonstrated operating need? The smallest useful app flow would let a team return to its saved first project, complete one missing provider step and verify disabled preparation from the same page. A second project must pass the installed scope and isolation checks above before the app can offer apply. These are design boundaries. They add no delivery Stories.

The examples are paper walkthroughs. Provider documentation establishes supported operations, and Pigboard source was checked at `c1733cee`. Effective tenant grants, rule payloads and secret binding, Cursor/Bitbucket execution identity, installed project expansion and a team’s first independently reviewed PR remain unverified. When separately authorized, a pilot should constrain both manager admission and worker triggers to one issue through Human Review, where the team inspects the PR, current review, CI and QA evidence. Actual Safeguard roles remain unknown. The [earlier handoff study](https://github.com/danielchappell/Pigboard/blob/83591178ae6d3455c9eb037a87e23a6aebcb46e0/docs/product/installation-experience-proposal.md) remains evidence for recovery. [PGB-95](https://scubapig.atlassian.net/browse/PGB-95) owns this design under [PGB-183](https://scubapig.atlassian.net/browse/PGB-183).
