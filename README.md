# Azure Sentinel SIEM Deployment & Threat Monitoring

## 🎯 Objective
Deploy a Microsoft Azure Sentinel SIEM instance, ingest data sources, and create analytics rules to detect threats.

## ☁️ Cloud Architecture
- Single Azure Tenant
- Azure Sentinel deployed on Log Analytics Workspace
- Data Sources:
  - **Azure Activity Logs**
  - **Windows Event Logs** (from simulated Azure VM using Microsoft Monitoring Agent/AMA)

![Architecture](architecture/azure_sentinel_arch.png)

## ⚙️ Deployment
Automated using ARM template **azuredeploy.json** to showcase Infrastructure-as-Code.

## 📊 Analytics Rules
1. **Impossible Travel Detection** (Azure AD logins)
2. **Suspicious Process Creation** (Event ID 4688 with encoded PowerShell command)

## 🚨 Incident Response
When alerts trigger:
- Review incident graph & entity timeline
- Investigate logs via KQL
- Assign incident to analyst (myself) for remediation
- Document response actions

---
Author: Mihir Trivedi  
