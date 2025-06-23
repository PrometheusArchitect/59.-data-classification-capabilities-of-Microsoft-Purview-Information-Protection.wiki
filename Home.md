### **Microsoft Purview: Data Classification & Exploration**

To meet compliance requirements and manage sensitive data, organizations need to **identify and classify important data** across their environment. Microsoft Purview provides tools like **data classification**, **sensitive information types**, and **explorers** to support this.

---

### **1. Data Classification Methods**

#### **Sensitive Information Types (SITs)**

* **Pattern-based** classifiers using regex or functions (e.g., credit card numbers, ID numbers).
* Includes **built-in** types and supports **custom SITs** for org-specific needs (e.g., employee IDs).
* Also supports **Exact Data Match (EDM)** classification, which uses known values from sensitive databases.
* SITs integrate with sensitivity labels, retention labels, and both **Purview** and **Priva** solutions.

#### **Trainable Classifiers**

* Use **AI and machine learning** to classify based on content type, not just patterns.
* Two types:

  * **Pre-trained** (ready to use, e.g., detect resumes, source code, harassment).
  * **Custom classifiers**: Trained using sample documents (positive examples) to create an accurate model.
* Work across M365 services like SharePoint, Exchange, and OneDrive (non-encrypted items only).

---

### **2. Data Exploration Tools in Purview**

#### **Content Explorer**

* Shows current snapshot of items with:

  * Sensitivity labels
  * Retention labels
  * Classified SITs
* Admins (with special permissions) can drill down into content stored in locations like SharePoint, Exchange, and OneDrive.
* **Highly restricted access** due to visibility into actual content.

#### **Activity Explorer**

* Monitors **user actions** on labeled data (e.g., label changes, file movements).
* Shows where and how sensitive data is used.
* Helps assess the effectiveness of data protection policies.
* Supports filters by label, file type, user, activity, etc.

---

**Summary:**
Microsoft Purview provides robust tools for **classifying**, **monitoring**, and **understanding sensitive data** through pattern recognition, AI classifiers, and data activity insights. These capabilities help organizations secure data, support compliance, and guide data governance strategies effectively.


