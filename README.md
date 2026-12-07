# Lab 01 — Hosting a Static Website on Azure Blob Storage

## 🎬 Watch Me Build This Lab!

[Watch the full walkthrough on Loom](https://www.loom.com/share/7b2ad67908054aad9d76b8bc47a45da7)

## Overview

In this lab I hosted a static website on Azure Blob Storage — no virtual machine, no web server to manage. Azure serves the site content directly from a storage container through a public endpoint.

The resource group was deleted after recording, so the live site is no longer up — the screenshots below show it working.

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

## Key Takeaway

Not every website requires a virtual machine or a dedicated server. By leveraging Azure's managed storage service, I simplified infrastructure management, reduced operational overhead, and minimized costs. This lab reinforced my understanding of Azure storage accounts, blob containers, redundancy options, and service endpoints.

## Cleanup

Delete the resource group `rg-lab01-betre` to remove all resources created in this lab.
