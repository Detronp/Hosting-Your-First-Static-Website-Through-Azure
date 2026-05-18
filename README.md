https://www.loom.com/share/e23b6b4f59004a74b95403ca67054fa6

# Hosting-Your-First-Static-Website-Through-Azure# 
Lab 01 – Hosting Your First Static Website in Azure

## Overview
This lab walks through deploying a simple static website using Microsoft Azure Blob Storage Static Website Hosting. Instead of configuring and managing a full web server, Azure handles the infrastructure while you focus on hosting content.

This project introduces:

- Microsoft Azure fundamentals
- Resource Groups
- Azure Storage Accounts
- Blob Storage
- Static Website Hosting
- Platform as a Service (PaaS)
- Serverless Hosting Concepts

By the end of this lab, you will have a publicly accessible website hosted directly from Azure Storage.

---

# Objective

Deploy a static HTML website to Azure using Azure Blob Storage Static Website Hosting.

---

# Architecture

```text
User Browser
      │
      ▼
Public Azure URL
      │
      ▼
Azure Storage Account
      │
      ▼
$web Container
      │
      ▼
index.html
