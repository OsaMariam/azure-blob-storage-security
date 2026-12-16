# Securing Azure Blob Storage, Lab 2: Least Privilege with Azure RBAC

**OSA MARIAM IYEN | CLOUD SECURITY PORTFOLIO**

> **In 30 seconds**
> - I created a test user with no access, then gave it two small roles: Reader on one storage account, and Storage Blob Data Reader on one container.
> - Signed in as that user, I could open and read the dummy invoice.
> - Delete and upload were both refused with "This request is not authorized to perform this operation using this permission", and the container was unchanged after the tests.

📄 **Full case study with all 13 screenshots:** [Lab2-Least-Privilege-with-Azure-RBAC.pdf](Lab2-Least-Privilege-with-Azure-RBAC.pdf)

Completed 16 December 2026 on a Microsoft Azure free trial subscription. Lab 2 of a three-lab project.

---

## 1. Project Title

Securing Azure Blob Storage, Lab 2: Give a user read-only access to one container and prove they cannot change anything.

## 2. Goal

Give a new user the least access they need to read invoices in `invoices-private`, and prove three things by signing in as that user: they can read the file, they cannot delete it, and they cannot upload new files.

## 3. Tools Used

- Microsoft Azure portal (same subscription and storage account as Lab 1)
- Microsoft Entra ID (user creation, password reset, Check access)
- Azure role-based access control (RBAC) with built-in roles
- Microsoft Edge as the test user's browser, separate from my admin session
- Notepad, for a harmless upload test file

## 4. What I Did

**Step 1: Created a test user with no access.** Lab Reader (`labreader`), cloud-only, auto-generated password, account enabled, Assignments left empty. *(Figures 1 to 2)*
> **Why I chose this:** testing with my own Owner account would prove nothing, because the Owner can do everything. A separate identity shows what a normal user actually gets.

**Step 2: Recorded a baseline before giving any access.** Check access on `stosablob01` showed 0 role assignments and 0 deny assignments for Lab Reader. *(Figure 3)*
> **Why I chose this:** a before picture proves that any access Lab Reader had later came from my assignments and nothing else.

**Step 3: Gave the Reader role on the storage account only.** Scoped to `stosablob01`, not the resource group or subscription, with the description "Lab 2: can see the storage account only, no changes". *(Figures 4 to 5)*
> **Why I chose this:** Lab Reader needs to find the storage account in the portal to reach the container. Reader lets them see it without changing anything, and it does not give access to the account keys.

**Step 4: Gave Storage Blob Data Reader on one container only.** The scope ends in `/containers/invoices-private`, with no condition and the description "Lab 2: can read files in invoices-private only, no upload or delete". *(Figures 6 to 7)*
> **Why I chose this:** the container is the smallest scope this role can sit on here. If another container is added later, Lab Reader cannot read it.

**Step 5: Signed in as Lab Reader.** In Microsoft Edge, with my admin session kept in my main browser. The first sign-in forced a password change and asked for MFA registration (security defaults are on). All resources showed one item only: `stosablob01`. *(Figure 8)*

**Step 6: Opened the container as Lab Reader.** The page showed **Authentication method: Microsoft Entra user account**, where my owner session had shown Access key. Every action ran under Lab Reader's own identity. *(Figure 9)*

**Step 7: Ran the three tests.** Read worked, with Save and Discard greyed out. Delete was clickable but refused. Upload of `upload-test.txt` was refused with the same message. The container still held one file afterwards. *(Figures 10 to 13)*

## 5. Investigation Summary

| Test | Who | Expected | Actual | Result |
|---|---|---|---|---|
| See resources in the portal | Lab Reader | Only stosablob01 | Only stosablob01 listed (Fig. 8) | Pass |
| Read dummy-invoice.txt | Lab Reader | Allowed | Invoice text shown (Fig. 10) | Pass |
| Delete dummy-invoice.txt | Lab Reader | Refused | Not authorized with this permission (Fig. 11) | Pass |
| Upload upload-test.txt | Lab Reader | Refused | Same error, 0 of 1 uploaded (Fig. 12) | Pass |
| Container after tests | Lab Reader | Unchanged | Still 1 item, 192 B (Fig. 13) | Pass |

## 6. Results / Findings

- Lab Reader could read the invoice, but delete and upload were refused by the storage service. The two roles gave exactly the access I planned and nothing more.
- The portal showed a clickable Delete button, but the request still failed. The permission check happens on the service, not in the buttons.
- Lab Reader could not use the account keys, so the portal switched to their Entra identity. Every action was tied to a named user.
- Lab Reader could see only `stosablob01` in All resources, because Reader was scoped to that one storage account.
- On first sign-in the tenant forced a password change and asked for MFA registration, because security defaults are on.

**What I would harden in production:**
- Assign roles to an Entra group instead of a named person, so access is managed in one place.
- Use time-limited access through Privileged Identity Management, and regular access reviews to remove access nobody needs.
- Disable shared key access on the storage account, so the key route does not exist for anyone.
- Turn on diagnostic logging for blob operations, so reads and refused writes are recorded.
- Remove test identities as soon as the work ends. I deleted Lab Reader at clean-up.

## 7. Skills Demonstrated

- Microsoft Entra ID: user creation, first sign-in and admin password reset
- Azure RBAC: built-in roles, scope selection, descriptions on role assignments
- Least privilege design down to a single container
- Separating access to the resource (Reader) from access to the data (Storage Blob Data Reader)
- Positive and negative access testing with a non-admin identity
- Reading Azure authorisation errors and Request IDs
- Troubleshooting sign-in and MFA registration problems
- Evidence-based documentation

## 8. What I Learned

- Seeing a resource and reading its data are two separate permissions in Azure. I needed both for this test, and I kept each one as small as I could.
- Lab Reader's Entra profile showed "Assigned roles: 0" even after I gave two roles. Entra directory roles and Azure resource roles are separate, so I check Azure role assignments for resource access.
- A button that looks available proves nothing. The real check happens when the request reaches the service.
- When a test account's password keeps failing, stop retrying and reset it as an admin. Repeated attempts can lock the account.
- A private browser window broke MFA registration with a BadRequest error. A normal window in a second browser worked.

---

**Next in this project:** Lab 3 (protecting the storage account with a delete lock).

*Email addresses, the tenant domain and the subscription ID are blurred in all published screenshots.*
