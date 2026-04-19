This document describes the full deployment process for the Cut Flowers Monitoring project. It is intended
for the personnel responsible for installation and configuration — **not the development team**.
Read through the entire plan before executing any steps. Do not skip sections.

***

## Project Overview
Team Beijing's Cut Flower Monitoring is a web-based application consisting of a frontend served via Apache2,
a MySQL database backend, and an n8n workflow automation engine integrated with Azure OpenAI
GPT-4.1. The system runs on an Ubuntu 22.04 virtual machine.

The development team will **not** be performing the deployment. All necessary configuration
details are documented in the pages below. 

***

## Stack Summary

| Component      | Technology            | Notes                                      |
|----------------|-----------------------|--------------------------------------------|
| OS             | Ubuntu 22.04 LTS      | Virtual machine                            |
| Web Server     | Apache2               | Custom ports and base path configured      |
| Database       | MySQL                 | Schema initialized via custom init script  |
| Automation     | n8n                   | Workflows imported from JSON files in repo |
| AI Integration | Azure OpenAI GPT-4.1  | Deployed via Azure AI Foundry              |

***

## Roles & Responsibilities

| Role                  | Responsibility                                                    |
|-----------------------|-------------------------------------------------------------------|
| Deployment Engineer   | Executes all installation and configuration steps                 |
| Azure Administrator   | Creates and configures the Azure OpenAI resource; provides API key and endpoint URL |
| Dev Team Contact      | Available for questions only — does not perform deployment        |

> **Note:** The Azure Administrator and Deployment Engineer may be the same person
> if the deployer has Azure subscription access. If they are different people, ensure
> the Azure OpenAI resource is fully set up (endpoint URL and API key obtained) **before**
> beginning the n8n configuration step.

***

## Deployment Phase Time Estimates

| Phase                            | Estimated Time |
|----------------------------------|----------------|
| Prerequisites & VM Setup         | 30 min         |
| Apache2 Installation & Config    | 15 min         |
| Frontend File Deployment         | 5 min         |
| MySQL Setup & DB Initialization  | 15 min         |
| n8n Installation & Config        | 20 min         |
| Azure OpenAI GPT-4.1 Setup       | 20 min         |
| Integration Verification         | 20 min         |
| **Total Estimated Time**         | **~2 hours** |

> These estimates assume the deployer has prior Linux/server experience. 
> Add buffer time for troubleshooting on first deployment.

***

## Repository Reference

| Resource               | Location in Repo                |
|------------------------|---------------------------------|
| n8n Workflow JSON files | `/backend/n8n/`                  |
| DB Initialization Script | `/backend/database_creation.sql`        |
| Frontend Files         | `/frontend/`                    |

- **Repository:** `[https://github.com/<org>/<repo>](https://github.com/saltysquatch04/beijing-flower-inc)`
- **Target Branch:** `main`

***

## Deployment Pages

Follow these pages **in order**:

1. [[Prerequisites & Environment Setup]]
2. [[Prerequisites & Environment Setup]]
3. [[VM & OS Configuration]]
4. [[Apache2 Installation & Configuration]]
5. [[Frontend File Deployment]]
6. [[MySQL Installation & Database Setup]]
7. [[n8n Installation & Configuration]]
8. [[Azure OpenAI GPT-4.1 Setup]]
9. [[System Integration & Verification]]
10. [[Backout Plan]]
11. [[Training & Handoff]]