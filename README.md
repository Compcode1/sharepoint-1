# Lab Status Report: SharePoint Online Secure Target Environment

### The Core Purpose
We have built a simulated secure "vault" inside SharePoint Online to house highly sensitive company data. This environment acts as our target asset. In the next phase of the project, we will build Microsoft Entra ID Conditional Access policies to act as the electronic security guards protecting this specific vault.

---

### Completed Configurations

1. The Repository (The Vault)
   * Location: "lab SharePoint site"
   * Component: A dedicated Document Library named "Secure-Repository".
   * Purpose: A clean, isolated container used exclusively for testing security boundaries, completely separated from normal company files.

2. The Classification Sensor (The Custom Label)
   * Component: A custom metadata column named "Data-Classification".
   * Options Configured: "Internal-Only" and "Restricted-PII".
   * Purpose: This allows the system to look at a file and instantly read its security clearance level, just like stamping a physical folder "Top Secret."

3. The Target Asset (The High-Value Data)
   * File Name: "Salary-and-PII-Master.txt"
   * Contents: Simulated confidential corporate revenue and human resources payroll data.
   * Active Security Tag: Assigned the "Restricted-PII" classification.
   * Current State: Safely synced and registered in the cloud database.

---

### Operational Blueprint for Future Testing
* Background Sync Delay: Because Microsoft 365 relies on eventual consistency across distributed data centers, any changes made to files, columns, or permissions in this library can take 15 to 30 minutes to fully index.
* Troubleshooting Baseline: If files disappear or the user interface freezes during testing, the client-side browser cache is likely desynchronized. The resolution is to close all active Incognito/InPrivate windows to destroy stale session tracking, open a fresh window, and force a hard refresh (Ctrl + F5).
