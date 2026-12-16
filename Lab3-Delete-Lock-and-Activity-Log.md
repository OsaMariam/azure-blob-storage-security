# Securing Azure Blob Storage, Lab 3: Protecting the Storage Account with a Delete Lock

**OSA MARIAM IYEN | CLOUD SECURITY PORTFOLIO**

> **In 30 seconds**
> - I put a Delete lock on my storage account and tried to delete it as the Owner. Azure refused: the account "can't be deleted because this resource or its parent has a delete lock".
> - The Activity Log recorded both the lock being added and the lock being removed, with my account and the time.
> - My free trial expired halfway through. I confirmed it from the Activity Log and the subscription status, set a US$2 budget alert, finished the lab, and cleaned up everything.

📄 **Full case study with all 15 screenshots:** [Lab3-Delete-Lock-and-Activity-Log.pdf](Lab3-Delete-Lock-and-Activity-Log.pdf)

Completed 16 December 2026 on Microsoft Azure (free trial, then pay-as-you-go). Lab 3 of a three-lab project.

---

## 1. Project Title

Securing Azure Blob Storage, Lab 3: Stop the storage account being deleted by accident, prove it, and check the audit trail.

## 2. Goal

Make sure nobody, including the Owner, can delete the storage account by mistake. Prove the lock works with a real delete attempt, confirm the Activity Log records who added and removed the lock, then clean up every lab resource.

## 3. Tools Used

- Microsoft Azure portal (same subscription and storage account as Labs 1 and 2)
- Azure resource locks (Delete lock)
- Azure Activity Log
- Cost Management budgets and alerts
- Microsoft Entra ID (to remove the test user at clean-up)

## 4. What I Did

**Step 1: Recorded a baseline.** The Locks page for `stosablob01` showed "This resource has no locks." *(Figure 1)*

**Step 2: Set up a Delete lock.** Name `do-not-delete-stosablob01`, type Delete, note "Lab 3: stop accidental deletion of the storage account". *(Figure 2)*
> **Why I chose this:** a Delete lock still lets people use the storage account and its files. A Read-only lock would also block normal work, which is too strong for storage people actually use.

**Step 3: Investigated why the lock did not appear.** A notification said the lock was being created, but the list stayed empty after Refresh and a full reload. The Activity Log had no lock entry, a notification showed US$0.00 credit remaining, and the subscription was **Disabled**. The trial had reached its 30-day limit during the lab, with a current cost of 0.00. *(Figures 3 to 4)*

**Step 4: Reactivated the subscription with a cost guardrail.** I upgraded to pay-as-you-go on the free Basic support plan. Once the subscription was Active again, I created `lab-safety-budget`: US$2 a month, email alert at 50% of actual cost (US$1). *(Figures 5 to 6)*
> **Why I chose this:** finishing the lab would cost close to nothing, but pay-as-you-go has no spending limit. The budget alert tells me straight away if anything starts costing money.

**Step 5: Applied the Delete lock.** The lock appeared with type Delete and scope `stosablob01`. *(Figure 7)*

**Step 6: Tried to delete the storage account as the Owner.** Azure showed "'stosablob01' can't be deleted because this resource or its parent has a delete lock. Locks must be removed before this resource can be deleted." The Delete button was greyed out. *(Figure 8)*

**Step 7: Removed the lock on purpose.** The Locks page went back to "This resource has no locks." *(Figure 9)*

**Step 8: Checked the Activity Log.** After a few minutes' delay, "Add management locks" appeared, then "Delete management locks" about ten minutes later. Both show Succeeded, the time and my account. *(Figures 10 to 11)*

**Step 9: Cleaned up every lab resource.** I deleted `rg-osa-bloblab` (it held only the storage account), confirmed the group no longer exists, deleted the test user Lab Reader, and checked All resources showed 0 of 0. *(Figures 12 to 15)*
> **Why I chose this:** anything left running costs money, and unused storage and accounts are a security risk. Deleting the whole resource group removes everything in one step.

## 5. Investigation Summary

| Test | Who | Expected | Actual | Result |
|---|---|---|---|---|
| Add lock after trial expired | Owner | Lock applied | Not applied, no log entry, subscription Disabled (Figs. 3 to 4) | Blocked by expired trial |
| Add lock after reactivation | Owner | Lock listed | do-not-delete-stosablob01, Delete, scope stosablob01 (Fig. 7) | Pass |
| Delete storage account with lock on | Owner | Refused | Delete greyed out, delete lock message (Fig. 8) | Pass |
| Lock added recorded | Activity Log | Entry with who and when | Add management locks, Succeeded, my account (Fig. 10) | Pass |
| Lock removed recorded | Activity Log | Entry with who and when | Delete management locks, Succeeded, my account (Fig. 11) | Pass |
| Clean-up | Owner | Nothing left | Group gone, test user deleted, 0 resources (Figs. 13 to 15) | Pass |

## 6. Results / Findings

- The Delete lock stopped the Owner, the most powerful role, from deleting the storage account. The portal greyed out Delete and named the lock as the reason.
- Deleting needed two deliberate steps: remove the lock, then delete. That second step is the protection against accidents.
- The Activity Log recorded adding and removing the lock with status, time and the account that did it. It took several minutes for entries to appear.
- My blocked delete attempt did not appear in the Activity Log, because the portal stopped it before any request was sent.
- The log showed changes to the storage account, not actions on files inside it. File-level activity needs storage diagnostic logs.
- When the trial expired, a notification still said the lock was being created. The Activity Log and the subscription status showed the truth.

**What I would harden in production:**
- Put Delete locks on the resource group or subscription for production workloads, so new resources are covered automatically.
- Limit who can add or remove locks to a small set of administrators.
- Send the Activity Log to a Log Analytics workspace and create an alert for "Delete management locks", so removing a lock is noticed straight away.
- Keep Activity Log data longer than the default by exporting it, so changes can be investigated later.
- Keep a budget alert on every subscription, as I did here before continuing.

## 7. Skills Demonstrated

- Azure resource locks: choosing a lock type and testing it against the Owner role
- Activity Log review: finding who changed what, and when
- Troubleshooting: using logs and subscription status instead of trusting a notification
- Cost control: free support plan, budget and alert before continuing on pay-as-you-go
- Safe clean-up: removing protection deliberately, deleting the resource group and test identities, checking nothing is left
- Evidence-based documentation

## 8. What I Learned

- A success notification is not proof. I check the resource itself and the Activity Log.
- A free trial ends at 30 days or when the credit runs out, whichever comes first. Mine ended on time with almost all the credit unused, and unused credit does not carry over.
- Locks apply to everyone, including the Owner. Permissions decide who can act, and a lock adds a safety catch on top.
- The Activity Log is several minutes behind, so I refresh and wait before deciding something was not recorded.
- Clean-up is part of the job. Finishing a lab means nothing is left running and no test accounts remain.

---

**This completes the three-lab project.** All lab resources were deleted on 16 December 2026.

*Email addresses, the tenant domain and the subscription ID are blurred in all published screenshots.*
