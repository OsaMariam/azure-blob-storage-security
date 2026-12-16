# Securing Azure Blob Storage, Lab 1: Blocking Anonymous Access

**OSA MARIAM IYEN | CLOUD SECURITY PORTFOLIO**

> **In 30 seconds**
> - I built a private Azure Blob Storage container and uploaded a dummy invoice to it.
> - As the owner, I could open and read the file inside Azure.
> - When I requested the same file URL anonymously from a different browser, Azure refused with `PublicAccessNotPermitted`, because I had disabled anonymous access for the whole storage account, not just the container.

📄 **Full case study with all 17 screenshots:** [Lab1-Securing-Azure-Blob-Storage.pdf](Lab1-Securing-Azure-Blob-Storage.pdf)

Completed 17 November 2026 on a Microsoft Azure free trial subscription. Lab 1 of a three-lab project.

---

## 1. Project Title

Securing Azure Blob Storage, Lab 1: Block anonymous access and prove it with a test.

## 2. Goal

Store a file that only authorised people should see (a supplier invoice), make sure no stranger on the internet can open it, and prove both sides: the owner can read it, an anonymous visitor cannot.

## 3. Tools Used

- Microsoft Azure portal (free trial subscription, East US region)
- Azure Storage account (StorageV2, general purpose v2) and Blob Storage
- Microsoft account two-step verification
- Microsoft Edge as the anonymous test client, separate from the browser signed in to Azure
- Notepad, to create a dummy invoice with no real data

## 4. What I Did

**Step 1: Secured my own account first.** I turned on two-step verification on the Microsoft account I use for Azure before building anything.

**Step 2: Created a dedicated, tagged resource group.** `rg-osa-bloblab` in East US, tagged Owner: Osa, Purpose: Blob Lab, Environment: Test. *(Figures 1 to 2)*
> **Why I chose this:** one resource group for the whole lab means one clean delete at the end, and the Test tag makes it clear nothing here serves real customers.

**Step 3: Created the storage account with secure settings.** `stosablob01` (Standard, LRS, Hot tier). I worked through every settings page rather than accepting defaults. On the Security page I left "Allow enabling anonymous access on individual containers" **unticked**, kept HTTPS-only transfer on, and kept minimum TLS at 1.2. *(Figures 3 to 10)*
> **Why I chose this:** disabling anonymous access at the account level is a guardrail. Even if someone later misconfigures a single container, the account will not let it become public.
>
> **Why LRS:** this is dummy test data, so the lowest-cost redundancy was the right trade-off. For real business data I would choose ZRS or GZRS.

**Step 4: Created a private container.** When I created `invoices-private`, the access level was locked to "Private (no anonymous access)" and Azure explained why: anonymous access is disabled on this storage account. *(Figures 11 to 12)*

**Step 5: Uploaded a dummy invoice.** `dummy-invoice.txt`, clearly labelled as fake. Blob properties confirm it is encrypted at rest (SERVER ENCRYPTED: true). *(Figures 13 to 14)*
> **Why I chose this:** lab work should never use real data. A labelled fake file means nothing real can leak, even if a test goes wrong.

**Step 6: Tested authorised access, then anonymous access.** I opened the file as the owner inside the portal. Then I opened the direct blob URL, `https://stosablob01.blob.core.windows.net/invoices-private/dummy-invoice.txt`, in Microsoft Edge with no Azure session. *(Figures 15 to 16)*

**Step 7: Checked the resource group.** It contains only the storage account, so nothing unexpected was created. I kept it in place for Labs 2 and 3. *(Figure 17)*

## 5. Investigation Summary

| Test | Who | Expected | Actual | Result |
|---|---|---|---|---|
| Read the file in the portal | Owner (signed in) | File opens | Invoice text shown (Fig. 15) | Pass |
| Request the blob URL | Anonymous visitor, different browser | Request refused | `PublicAccessNotPermitted` (Fig. 16) | Pass |
| Try to create a public container | Owner | Option blocked | Locked to Private with explanation (Fig. 11) | Pass |

## 6. Results / Findings

- The authorised owner could read the file. An anonymous request to the same URL was refused with `PublicAccessNotPermitted`.
- The account-level setting overrides container settings: Azure would not even offer a public option when creating a container.
- Every Azure error carries a Request ID and timestamp, which an analyst can use to trace that exact request in the logs.

**What I would harden in production:**
- Disable shared key access and use Microsoft Entra ID with RBAC, so a leaked key cannot open everything (the focus of Lab 2).
- Restrict network access to selected networks or a private endpoint, so authorisation is not the only line of defence.
- Enable Microsoft Defender for Storage, and use ZRS or GZRS for real data.

## 7. Skills Demonstrated

- Azure resource organisation: subscriptions, resource groups and tagging
- Secure storage account configuration (anonymous access, HTTPS only, TLS 1.2, soft delete, encryption at rest)
- Access control testing: proving both authorised and unauthorised outcomes
- Reading and interpreting Azure error responses
- Cost awareness: LRS for test data, one resource group for clean-up
- Evidence-based documentation

## 8. What I Learned

- Two locks are better than one: the network decides who can reach the storage, authorisation decides who can get in. Here I deliberately left the network open to prove authorisation works on its own.
- The portal page URL and the blob URL are different things. My first test used the portal address, which proved nothing because I was signed in. The real test needs the direct blob URL.
- Small details break deployments: a leading space in a container name was rejected, and tag names and values must be the right way round to be searchable.

---

**Next in this project:** Lab 2 (least privilege with RBAC) and Lab 3 (protecting resources with a delete lock).

*Email address and subscription ID are blurred in all published screenshots.*
