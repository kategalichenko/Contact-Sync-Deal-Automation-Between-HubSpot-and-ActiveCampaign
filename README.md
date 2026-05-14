# Contact Sync & Deal Automation Between HubSpot and ActiveCampaign

## My Role
Workflow Automation and Integration Specialist

---

## Project Overview
This project is a **Make.com automation workflow** designed for lead processing and CRM synchronization between **HubSpot** and **ActiveCampaign**.

The system receives lead data via webhook, evaluates whether a contact already exists in both CRMs, and dynamically routes the workflow based on this condition.

The main goal was to ensure data consistency between HubSpot and ActiveCampaign and automate lead processing through conditional CRM logic, while preventing duplicate contact creation.

---

## Workflow Logic

The automation follows two main paths:

### New Lead Flow
- Receive lead data via webhook  
- Check if contact exists in HubSpot and ActiveCampaign  
- Create new contact in HubSpot  
- Create and open a new deal  
- Link contact and deal  
- Sync contact to ActiveCampaign  

### Existing Lead Flow
- Detect existing contact  
- Create a new deal only  
- Associate deal with existing contact  
- Prevent duplicate contact creation  

---

## Workflow Screenshot

The image below shows the implemented automation workflow:

<img width="1770" height="591" alt="hubspot-activecampaign-sync png" src="https://github.com/user-attachments/assets/f43e0334-2bfe-4337-bfd0-5a991a80d543" />

---

## Key Features
- Real-time lead capture via webhook  
- Contact existence check across CRM systems (HubSpot + ActiveCampaign)  
- Conditional routing logic (new vs existing lead)  
- Automated contact creation and updates  
- Deal creation and association logic  
- Prevention of duplicate contact creation  
- Data synchronization between CRM systems  

---

## Result
- Prevented creation of duplicate contacts  
- Ensured data consistency between HubSpot and ActiveCampaign  
- Reduced manual CRM management workload  
- Automated lead processing and routing  

---

## Tools Used
- Make.com  
- HubSpot CRM  
- ActiveCampaign  
