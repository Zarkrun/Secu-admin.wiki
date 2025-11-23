**Group 13** 
 
Gaylor Lamand

Charles Robert

Hippolyte Amory
# Lab 4: Active Directory & FSMO Roles


## 1. Introduction
The objective of this lab is to understand the redundancy of Active Directory Services and the impact of FSMO (Flexible Single Master Operations) roles. We deployed a second Domain Controller (DC) to ensure high availability and simulated failures of the primary FSMO holder.

**Infrastructure:**
* **Domain:** `group13.lab`
* **DC-01:** Primary DC (Initial FSMO Holder).
* **DC-02:** Secondary DC (Deployed for redundancy).

---

## 2. Infrastructure Setup
To ensure redundancy, we deployed a second server (`DC-02`). We configured it with a static IP and set its DNS to point to `DC-01`. We then promoted it to a Domain Controller using the "Add a domain controller to an existing domain" option .

To verify the initial FSMO placement, we used the command:

    netdom query fsmo

---

## 3. FSMO Failure Simulation
We shut down `DC-01` (the FSMO holder) and attempted various administrative tasks on `DC-02` to observe the impacts.

### A. Schema Master
* **Role:** Manages the structure (schema) of the Active Directory.
* **Action:** We tried to add a new attribute using `ADSI Edit`.
* **Observation:** The operation failed immediately. The console returned an error stating the Schema Master was unavailable.
* **Impact:** Low for users. Admins cannot modify the schema (e.g., for installing Exchange).

### B. Domain Naming Master
* **Role:** Manages the addition/removal of domains in the forest.
* **Action:** We tried to create a new child domain via `Active Directory Domains and Trusts`.
* **Observation:** The wizard halted, stating it could not contact the Domain Naming Master.
* **Impact:** Low. Preventing forest structural changes does not affect daily user operations.

### C. RID Master
* **Role:** Allocates pools of RIDs to DCs for creating unique SIDs.
* **Action:** We attempted to create multiple users on `DC-02`.
* **Observation:** Creation worked initially (using the local RID pool). However, once the pool is exhausted, object creation fails completely as the DC cannot request a new block.
* **Impact:** Medium. New users/computers cannot be created once the local pool runs dry.

### D. PDC Emulator (Critical)
* **Role:** Manages passwords, account lockouts, and time sync.
* **Action:** We changed a user password and attempted to log in immediately.
* **Observation:** Password updates were not replicated instantly. We also noted potential time drift risks.
* **Impact:** High. Users face login failures and account lockout issues.

### E. Infrastructure Master
* **Role:** Maintains references to objects from other domains.
* **Action:** We manipulated group memberships.
* **Observation:** No visible error occurred.
* **Analysis:** In a **Single Domain** environment, this role is not critical. It is only vital in multi-domain forests.

---

## 4. Failover Procedure (Role Transfer)
To restore full functionality or perform maintenance, we transferred roles to `DC-02`.

**Steps for RID, PDC, and Infrastructure:**
1. Open `Active Directory Users and Computers` on `DC-02`.
2. Right-click the domain > `Operations Masters`.
3.For each tab (RID, PDC, Infrastructure), click `Change`.

**Steps for Domain Naming:**
1. Open **Active Directory Domains and Trusts**.
2. Right-click **Operations Master** > **Change**.

**Verification:**
We ran `netdom query fsmo` on `DC-02` to confirm the transfer.

---

## 5. Q&A

**1. What are the impacts of each FSMO role crashing?**
***Schema/Domain Naming:** No impact on users; admins cannot modify forest structure .
* **RID Master:** Object creation stops after the local pool is empty.
* **PDC Emulator:** Immediate login/password issues and time drift.
* **Infrastructure Master:** No impact in single-domain; stale cross-domain references in multi-domain.

**2. Strategies to minimize impacts?**
* **Redundancy:** Deploy at least two DCs.
* **Monitoring:** Alert on FSMO unavailability or RID pool exhaustion.
* **Backups:** Regular System State backups.
* **Placement:** Put the PDC Emulator on the most reliable hardware.

---

## 6. Conclusion
This lab demonstrated that while Active Directory services (DNS, Auth) are redundant with a second DC, FSMO rolesare single points of failure for administrative changes. The PDC Emulatoris the most critical role for user experience, whereas the Infrastructure Masteris negligible in a single-domain setup.