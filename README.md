# GoHighLevel Workflow Fixes

Practical troubleshooting for CRM builders, agency teams, and GoHighLevel (GHL) administrators. Start with one problem, understand the cause, and verify the fix with dummy records before touching live data.

Maintained by **Arham Tahir**, CRM automation specialist. This is an independent resource, not an official HighLevel product or support channel.

**Start here:** [How to use the guides](HOW-TO-USE.md) · [CC BY 4.0 license](LICENSE.md) · [First troubleshooting guide](#fix-001-gohighlevel-creates-duplicate-opportunities-when-a-lead-submits-a-form-twice)

## Fix 001: GoHighLevel creates duplicate opportunities when a lead submits a form twice

**Quick answer:** Check whether multiple workflows create the same opportunity, whether repeat submissions re-enter a workflow, and whether the creation step permits duplicates. Decide what makes an opportunity unique before changing any settings.

### 1. Identify the cause

- Pick a test contact and reproduce the issue using a dummy form submission.
- Inspect workflow execution history for that contact. Identify every automation that creates or moves an opportunity.
- Check whether repeated submissions should create a new deal or update an existing one. A second property inquiry can be legitimate; a retried submission of the same inquiry is not.
- Record the intended pipeline, stage and owner before testing changes.

### 2. Build an explicit find-or-create path

For a sales process where each contact should have only **one active deal in a particular pipeline**:

1. Start from the intended form submission trigger, with the form selected explicitly.
2. Add **Find Opportunity** and narrow the match to the intended pipeline and active status. Where contacts can have parallel projects, include a stable project reference in an opportunity field; do not rely on the most recently created card alone.
3. On the found path, update only the matching opportunity. Preserve fields such as owner or value unless you intend to change them.
4. On the not-found path, create an opportunity only if the event represents a new deal. Review the creation-step duplicate behavior against the account's pipeline rules. If you need multiple legitimate deals for one contact, design a separate, reliable project identifier; a simple duplicate toggle is not a project-level uniqueness check.
5. Keep duplicate outbound notifications out of this path until the workflow passes the tests below.

> The account-level permission for multiple opportunities in one pipeline is distinct from a workflow action's duplicate setting. The Create Opportunity action uses contact ID for its duplicate check, not the opportunity name. Test across pipelines before changing either setting [1–3].

### 3. Test before publishing

Use an isolated test location or a safely restricted draft workflow. Disable real email, SMS and downstream integrations for the test. These are expected results, not claims of a completed live test.

| Test case | Expected outcome |
| --- | --- |
| First submission for a new fictional contact | One intended sales card is created |
| Same contact submits the same inquiry again | Existing target card is reused; no extra card |
| Same contact has a separate support opportunity | Support card and status remain unchanged |
| A distinct project is received | New deal only if the workflow intentionally supports multiple projects |
| Two near-simultaneous submissions | No unnoticed duplicate; inspect both executions and add stronger idempotency controls if needed |

If any result differs, stop and inspect the matching filters and execution logs. Do not bulk-delete opportunities or globally change account settings to mask the symptom. A find-then-create sequence alone is not a guarantee against concurrent requests.

### Common gotchas

- If Find Opportunity matches several cards, it selects one according to its earliest/latest setting. Narrow the filters instead of treating every match as the correct deal.
- Changing an opportunity owner may also change the contact owner when owner sync is active. Check both records separately [4].
- An opportunity-based workflow may run once per opportunity when the corresponding workflow setting is enabled. Review this deliberately for your use case [5].

### Official references

Reviewed December 24, 2026. Interface names may change; verify the current behavior in your own test location.

1. [Find Opportunity](https://help.gohighlevel.com/support/solutions/articles/155000004751-workflow-action-find-opportunity)
2. [Create Opportunity](https://help.gohighlevel.com/support/solutions/articles/155000004752-workflow-action-create-opportunity)
3. [Multiple opportunities in the same pipeline](https://help.gohighlevel.com/support/solutions/articles/48001066144)
4. [Add Owner to Opportunity](https://help.gohighlevel.com/support/solutions/articles/155000004754-workflow-action-add-owner-to-opportunity)
5. [Multiple opportunities in workflows](https://help.gohighlevel.com/support/solutions/articles/155000003440-multiple-opportunities-toggle-in-workflows)

## Have a workflow problem?

Open an issue with the trigger, expected result and observed behavior. Please use fictional examples and never include API tokens, customer records, private URLs or account credentials. If this guide helped you, star the repository to find it again.
