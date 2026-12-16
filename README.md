# Securing Azure Blob Storage

**OSA MARIAM IYEN | CLOUD SECURITY PORTFOLIO**

A three-lab project in Microsoft Azure. I stored a dummy invoice in Blob Storage, then locked it down in three layers and tested each one: no anonymous access, read-only access for one user, and protection against deletion. Every result is backed by screenshots.

Completed November to December 2026. All lab resources were deleted on 16 December 2026.

---

## The labs

| Lab | What I proved | Write-up | Full case study |
|---|---|---|---|
| **1. Blocking anonymous access** | An anonymous request to the file URL was refused with `PublicAccessNotPermitted`, while the owner could read it. | [Lab 1 page](Lab1-Blocking-Anonymous-Access.md) | [PDF, 17 screenshots](Lab1-Securing-Azure-Blob-Storage.pdf) |
| **2. Least privilege with Azure RBAC** | A test user with Reader on the storage account and Storage Blob Data Reader on one container could read the invoice, but delete and upload were refused. | [Lab 2 page](Lab2-Least-Privilege-with-Azure-RBAC.md) | [PDF, 13 screenshots](Lab2-Least-Privilege-with-Azure-RBAC.pdf) |
| **3. Delete lock and Activity Log** | A Delete lock stopped even the Owner from deleting the storage account, and the Activity Log recorded who added and removed the lock. | [Lab 3 page](Lab3-Delete-Lock-and-Activity-Log.md) | [PDF, 15 screenshots](Lab3-Delete-Lock-and-Activity-Log.pdf) |

## Setup

- **Resource group:** `rg-osa-bloblab` (East US), tagged Owner, Purpose and Environment
- **Storage account:** `stosablob01` (StorageV2, LRS, Hot), anonymous access disabled, HTTPS only, TLS 1.2, soft delete on
- **Container:** `invoices-private`, holding `dummy-invoice.txt` (fake data only)
- **Test identity:** Lab Reader, a cloud-only Entra ID user with no access until I assigned it

## Results at a glance

| Test | Result |
|---|---|
| Anonymous request to the blob URL | Refused |
| Test user reads the invoice | Allowed |
| Test user deletes the invoice | Refused |
| Test user uploads a file | Refused |
| Owner deletes the locked storage account | Refused |
| Lock added and removed show in the Activity Log | Recorded, with who and when |
| Clean-up | 0 resources left, test user deleted |

## Skills shown

- Secure Azure Storage configuration
- Microsoft Entra ID users and Azure RBAC at storage account and container scope
- Positive and negative access testing
- Resource locks and Activity Log review
- Troubleshooting from logs and subscription status
- Cost control with budgets and alerts, and full clean-up
- Evidence-based documentation

## Tools

Microsoft Azure portal, Azure Blob Storage, Microsoft Entra ID, Azure RBAC, resource locks, Activity Log, Cost Management budgets.

---

*Email addresses, the tenant domain and the subscription ID are blurred in all published screenshots. No real data was used.*
