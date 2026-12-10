# Lab 01 — Hosting a Static Website on Azure Blob Storage

## 🎬 Watch Me Build This Lab!

[Watch the full walkthrough on Loom](https://www.loom.com/share/7b2ad67908054aad9d76b8bc47a45da7) — 3m05s walkthrough (Dec 3 Loom re-upload).

## Overview

In this lab I hosted a static website on Azure Blob Storage — no virtual machine, no web server to manage. Azure serves the site content directly from a storage container through a public endpoint. The resource group was deleted after recording, so the live site is no longer up — the screenshots below show it working.

## Business Problem

A simple site does not need a server to patch and pay for around the clock. Running a VM just to serve static pages means paying for compute 24/7, patching an operating system, and maintaining a web server for content that never changes on the server side. Blob hosting is cheap, always available, and scales on its own — so a small business or team can publish a site without taking on server administration for it.

## Skills Demonstrated

- Azure resource groups and clean, one-delete lab organization
- Azure Storage accounts and blob containers
- Enabling the static website feature (`$web` container, index and error documents)
- Choosing a redundancy option (Standard LRS) for a lab workload
- Verifying a deployment through its public service endpoint

## Key Lessons Learned

- Not every website needs a VM. For static content, a managed storage service removes the OS and web-server patching burden entirely.
- The `$web` container is created automatically when I enable static website hosting — I don't create it by hand.
- The index document name I configure has to match the uploaded file exactly, or visitors get the error document instead of the site.
- A dedicated resource group makes cleanup honest and complete: deleting `rg-lab01-betre` removed everything, which is why the site is down now and I say so rather than linking a dead endpoint as if it were live.

## Architecture

![Lab 01 architecture diagram](lab01-static-website-architecture-diagram.png)

## What I Built

- **Resource group:** `rg-lab01-betre` (East US) — a dedicated group so cleanup is one delete
- **Storage account:** `stlab01betre` — Standard performance, LRS redundancy (sufficient for a lab, keeps costs low)
- **Static website:** Enabled, with `index.html` as the index document and `404.html` as the error document
- **Container:** `$web` — created automatically by Azure when the static website feature is enabled
- **Endpoint:** the primary web endpoint Azure provides for the storage account

## Steps

1. Created a dedicated resource group (`rg-lab01-betre`) in East US to organize everything for this project.
2. Created a storage account (`stlab01betre`) inside the resource group, Standard LRS.
3. Enabled the **Static website** feature on the storage account and set the index document to `index.html` and the error document to `404.html`.
4. Azure automatically created the `$web` container and provided the primary endpoint.
5. Uploaded `index.html` into the `$web` container.
6. Verified the site by opening the primary endpoint in a browser — the page loaded, confirming the static website is hosted in Azure.

## Verification

I opened the primary web endpoint in a browser and the page loaded, confirming Azure was serving `index.html` from the `$web` container. The screenshots below show the resource group, storage account, static website settings, the `$web` container with `index.html`, and the live site as it appeared before teardown. After recording I deleted `rg-lab01-betre`, so the site is **down** — this README does not claim a live site.

## Screenshots

### 1. Resource group
![Resource group](screenshots/01-resource-group.png)

### 2. Storage account
![Storage account](screenshots/02-storage-account.png)

### 3. Static website settings
![Static website settings](screenshots/03-static-website-settings.png)

### 4. The $web container with index.html
![$web container](screenshots/04-web-container.png)

### 5. The live site
![Live site](screenshots/05-live-site.png)

## Decision Record

| Decision | Why I made it |
|---|---|
| Blob Storage static website instead of a VM | The content is static; a VM would add cost and patching for no benefit in this lab. |
| Standard performance, LRS redundancy | Sufficient for a lab and keeps costs low; I was not testing geo-redundancy or premium performance. |
| Dedicated resource group `rg-lab01-betre` in East US | Everything for the lab lives in one place, so cleanup is a single delete with nothing left billing. |
| `index.html` / `404.html` as index and error documents | The standard pair Azure expects, so the root URL serves the homepage and unknown paths get a controlled error page. |

## Troubleshooting Matrix

| Symptom | What I would check |
|---|---|
| Site shows 404 | Confirm static website hosting is enabled and the index document name matches the uploaded file exactly. |
| Old content showing | Check the file was uploaded to `$web` (not another container) and allow for browser caching. |
| Access denied | Verify the container access level and that I am using the web endpoint, not the blob endpoint. |
| Endpoint does not resolve at all | Confirm the storage account and resource group still exist — in this lab they were deleted after recording, so the site being down is expected. |

## Production Readiness / What I'd Do Differently

This is a lab, presented as a lab. For a production site I would add a custom domain with HTTPS, put Azure CDN / Front Door in front for caching and TLS, choose redundancy based on the availability requirement instead of defaulting to LRS, and deploy content through a repeatable pipeline (for example AzCopy or Azure CLI in CI) instead of a manual upload. I would also keep the resource group instead of deleting it — here deletion was deliberate teardown to stop cost.

## Key Takeaway

Not every website requires a virtual machine or a dedicated server. By leveraging Azure's managed storage service, I simplified infrastructure management, reduced operational overhead, and minimized costs. This lab reinforced my understanding of Azure storage accounts, blob containers, redundancy options, and service endpoints.

## Cleanup

Delete the resource group `rg-lab01-betre` to remove all resources created in this lab. I already did this after recording, so no resources from this lab are running and the site is down.
