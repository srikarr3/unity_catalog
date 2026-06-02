# 🛡️ Databricks Unity Catalog

This repository serves as a study resource and portfolio, demonstrating enterprise data governance, secure cloud storage design, and data cataloging inside the Databricks Lakehouse.

---

## 📖 Table of Contents
1. [What is Unity Catalog?](#1-what-is-unity-catalog)
2. [Why Unity Catalog is the Databricks Backbone](#2-why-unity-catalog-is-the-databrics-backbone)
3. [The Global Sharing Paradigm: "Define Once, Secure Everywhere"](#3-the-global-sharing-paradigm-define-once-secure-everywhere)
4. [The Securable Objects Hierarchy](#4-the-securable-objects-hierarchy)
5. [Deep Dive: Managed vs. External Tables](#5-deep-dive-managed-vs-external-tables)
6. [Deep Dive: Unity Catalog Volumes (Non-Tabular Files)](#6-deep-dive-unity-catalog-volumes-non-tabular-files)
7. [Unity Catalog Functions (Schema-Scoped UDFs)](#7-unity-catalog-functions-schema-scoped-udfs)
8. [Step-by-Step Azure Administrator Setup Guide (From Scratch)](#8-step-by-step-azure-administrator-setup-guide-from-scratch)
9. [Practical Debugging Scenario: Automated Lineage in Action](#9-practical-debugging-scenario-automated-lineage-in-action)
10. [Data Masking & Row-Level Filtering (Security Gates)](#10-data-masking--row-level-filtering-security-gates)
11. [The Five Pillars of Data Governance](#11-the-five-pillars-of-data-governance)
12. [Unity Catalog Interview Questions](#12-unity-catalog-interview-questions)

---

## 1. What is Unity Catalog?

**Databricks Unity Catalog** is a centralized governance solution for the Data Intelligence Platform. It provides centralized access control, auditing, data lineage, quality monitoring, and data discovery across multiple Databricks workspaces.

> [!NOTE]
> Historically, Databricks relied on localized, workspace-scoped **Hive Metastores**. Unity Catalog replaces this model with a unified **Global Metastore** that bridges governance across your entire enterprise cloud deployment.

---

## 2. Why Unity Catalog is the Databricks Backbone

Traditional Databricks environments focused heavily on local PySpark coding inside isolated workspaces. However, in modern enterprise architectures, **Unity Catalog is the absolute backbone** of the ecosystem. 

### The Evolution of Databricks
Databricks has undergone a significant evolution:
*   **The Early Era:** Databricks functioned primarily as a **managed orchestration layer on top of Apache Spark**. Its main value was removing the infrastructure friction of manually spinning up virtual machine (VM) cluster managers, configuring nodes, and writing bare PySpark configurations.
*   **The Modern Era:** Today, Databricks is the leading **end-to-end AI and Data Intelligence Platform**. It goes far beyond cluster management to cover big data engineering, SQL data warehousing, real-time analytics, machine learning, and generative AI orchestration.

As Databricks scaled to cover AI models, custom pipelines, and distributed data lakes, traditional local Hive Metastores became obsolete. **Unity Catalog was built to solve this scale problem.** It provides a centralized backbone that governs not just tabular database structures, but raw cloud storage files (Volumes), MLflow model weights, and custom user-defined logic.

Without Unity Catalog:
*   You cannot build secure, governed production-grade Delta tables.
*   Lineage across pipelines is invisible, making debugging difficult.
*   Storage credentials (like SAS tokens, access keys, or DBFS mounts) must be manually maintained inside notebooks, exposing credentials to security leaks.
*   Data access permissions are fragmented across separate workspaces.

With Unity Catalog, governance is centralized, storage access is abstracted, and access logging is fully transparent.

---

## 3. The Global Sharing Paradigm: "Define Once, Secure Everywhere"

A major advantage of Unity Catalog is its workspace-decoupled architecture. Under the old Hive Metastore model, data metadata was locked inside a single workspace. 

Unity Catalog establishes a **"Define Once, Secure Everywhere"** architecture:

```
                          ┌───────────────────────┐
                          │   Unity Metastore     │  (Global Governance Root)
                          └───────────┬───────────┘
                                      │
             ┌────────────────────────┼────────────────────────┐
             │                        │                        │
 ┌───────────▼────────────┐┌──────────▼────────────┐┌──────────▼────────────┐
 │  Workspace 1 (Dev)     ││  Workspace 2 (Staging)││  Workspace 3 (Prod)   │
 └────────────────────────┘└────────────────────────┘└────────────────────────┘
             ▲                        ▲                        ▲
             │                        │                        │
             └────────────────────────┴────────────────────────┘
                        (Access Unified Catalogs & Schemas)
```

1.  **Global Metastore Sharing:** A single Unity Catalog Metastore is created per region. All workspaces within that region connect to this central metastore.
2.  **Cross-Workspace Access:** Once a catalog, schema, table, or volume is registered, it can be shared and queried across dev, staging, and production workspaces instantly, subject to centralized RBAC permissions.
3.  **Unified Storage Consolidation:** All managed table structures write to a consolidated storage container, avoiding the proliferation of fragmented storage accounts.

---

## 4. The Securable Objects Hierarchy

Unity Catalog introduces a structured **Three-Level Namespace** (`catalog.schema.table_or_volume`) to catalog and manage data assets securely.

```mermaid
graph TD
    A["Metastore (Regional Metadata Root)"] --> B["Catalog (Level 1 - e.g., prod_catalog)"]
    B --> C["Schema / Database (Level 2 - e.g., sales_schema)"]
    C --> D["Tables & Views (Tabular Assets)"]
    C --> E["Volumes (Files - e.g., model_weights)"]
    C --> F["Functions (SQL / Python UDFs)"]
    C --> G["Models (MLflow models)"]
```

### Securable Objects Defined:
1.  **Metastore:** The top-level container for metadata in Unity Catalog. It registers metadata about databases, tables, volumes, and credentials and handles access permissions. Metastores run per cloud region and can be shared across multiple workspaces in that region.
2.  **Catalog:** The first level of the data hierarchy, used to organize your data assets (e.g., separating `dev`, `staging`, and `prod`).
3.  **Schema (also called Database):** The second level of the hierarchy. Contains tables, views, volumes, models, and custom user-defined functions (UDFs).
4.  **Securable Entities (Tables, Views, Volumes, Functions):** The actual assets containing data or logic that users query and manipulate.

---

## 5. Deep Dive: Managed vs. External Tables

Understanding table types is critical for optimizing storage cycles, data pipelines, and database administration.

| Architectural Feature | Managed Tables | External Tables |
| :--- | :--- | :--- |
| **Data File Storage Location** | Stored in the default **Metastore storage location** (inside your managed cloud storage bucket/container). | Stored in a custom **External Location** path (your S3 bucket/ADLS Gen 2 directory) defined during table creation. |
| **Metadata Management** | Managed entirely by Unity Catalog. | Managed by Unity Catalog. |
| **`DROP TABLE` Lifecycle Behavior** | **Both** the metadata in Unity Catalog and the physical data files in cloud storage are **deleted permanently**. | Only the metadata in Unity Catalog is deleted. **The physical files in cloud storage remain intact**. |
| **Target Storage Ownership** | Governed and controlled strictly by the Databricks system. | Owned and managed by your enterprise cloud infrastructure team. |
| **Best Use Case** | Scratch tables, intermediate transformation tables (Bronze/Silver/Gold) where files do not need direct external access. | Golden records shared with external SaaS systems (e.g., Snowflake, PowerBI, legacy Spark clusters). |

---

## 6. Deep Dive: Unity Catalog Volumes (Non-Tabular Files)

Historically, managing non-tabular files (like PDFs, raw CSVs, ML model weights, audio, images) required configuring insecure DBFS mount points. Unity Catalog solves this using **Volumes**.

> [!IMPORTANT]
> A **Volume** is a securable object in Unity Catalog representing a path to a directory in cloud storage. Access is governed via Unity Catalog standard privileges (`READ VOLUME`, `WRITE VOLUME`).

*   **Managed Volumes:** Stored inside the default schema storage location. If you drop a Managed Volume, the underlying cloud files are deleted.
*   **External Volumes:** Maps directly to a custom external cloud directory path. Dropping the volume in Unity Catalog only deletes the metadata reference; files in your cloud bucket are untouched.

---

## 7. Unity Catalog Functions (Schema-Scoped UDFs)

In Unity Catalog, User-Defined Functions (UDFs) are registered directly as schema-level securable objects. This allows teams to build, govern, and reuse calculation logic across multiple Databricks workspaces in your organization.

### Key Benefits of Unity Catalog UDFs:
*   **Centralized Business Logic:** Define a logic once (e.g., standardizing corporate discount rates, currency conversion, or metric calculations) and grant cross-workspace access to it.
*   **Standardized Security Masking:** UDFs can encapsulate masking logic that is evaluated against user context functions such as `is_member()` or `current_user()`.
*   **Multi-Language Support:** Define functions using standard SQL expressions or custom Python logic.

*Example UDF Definition (SQL):*
```sql
CREATE FUNCTION prod_catalog.sales.apply_markup(price DOUBLE)
  RETURNS DOUBLE
  COMMENT 'Applies standard 5% markup to regional sales price'
  RETURN price * 1.05;
```

Once defined, other developers can query it globally (e.g., `SELECT apply_markup(revenue) FROM sales_table`) provided they have the `EXECUTE` privilege on that function.

---

## 8. Step-by-Step Azure Administrator Setup Guide (From Scratch)

To master Unity Catalog, you must know how to configure the underlying cloud storage integration from scratch as an Administrator or Lead Data Engineer. Here is the exact Azure implementation guide:

### Step 1: Create an Azure Resource Group
Initialize a unified folder inside your Azure subscription to hold all related data engineering resources:
*   Name: `rg-databricks-unity`
*   Region: `East US` (or your preferred region)

### Step 2: Provision Azure Data Lake Storage (ADLS) Gen 2
Create your physical data storage lake with high-performance configurations:
1.  Search for **Storage Account** in the Azure portal and click **Create**.
2.  Provide a globally unique name: `stdatalakeucmain`.
3.  **Critical Configuration:** Under the **Advanced** tab, ensure **Hierarchical Namespace** is **Enabled** (this converts standard object storage into a true big-data-analytics ready filesystem directory structure).
4.  Set performance to **Standard** and replication to **Locally Redundant Storage (LRS)** to minimize costs.
5.  Create a Container inside the storage account called `unity-metastore-root` to act as your central storage folder.

### Step 3: Deploy Azure Databricks Premium Workspace
Create your collaborative analytics workspace:
1.  Search for **Azure Databricks** and click **Create**.
2.  Provide a name: `db-unity-workspace`.
3.  Set the **Pricing Tier** to **Premium** (or Premium 14-Day Free Trial). *Premium is required to enable Unity Catalog.*
4.  Specify a dedicated **Managed Resource Group** name (e.g., `rg-db-unity-managed`) where Databricks will spin up virtual networks (VNets), disks, and compute VMs under-the-hood.

### Step 4: Configure the Azure Access Connector
This connector acts as the secure identity bridge between Databricks and Azure:
1.  Search Azure Portal for **Access Connector for Azure Databricks** and click **Create**.
2.  Provide a name: `ac-databricks-unity`.
3.  Select the **System Assigned Managed Identity** option.
4.  Once deployed, navigate to the connector's **Overview** page and copy its **Resource ID** (you will need this in Databricks).

### Step 5: Assign Storage Role Permissions
Grant the Access Connector secure permission to read/write storage:
1.  Navigate back to your ADLS Gen 2 Storage Account (`stdatalakeucmain`).
2.  Click **Access Control (IAM)** ➡️ **Add role assignment**.
3.  Select the role: **Storage Blob Data Contributor**.
4.  Assign access to **Managed Identity** ➡️ select your Access Connector (`ac-databricks-unity`).
5.  Save and apply. Now the identity has secure, passwordless storage permissions.

### Step 6: Create the Unity Catalog Metastore
1.  Log in to your Azure Databricks account console (`accounts.azuredatabricks.net`).
2.  Navigate to **Data** ➡️ **Metastores** ➡️ **Create Metastore**.
3.  Provide a name (e.g., `eastus-metastore`) and select the matching cloud region (`East US`).
4.  Define the ADLS Gen 2 path for your metastore root container:
    `abfss://unity-metastore-root@stdatalakeucmain.dfs.core.windows.net/`
5.  Provide the Access Connector's **Resource ID** (copied in Step 4) inside the Access Connector field.
6.  Save the Metastore, select your active **Premium Workspace** (`db-unity-workspace`), and click **Assign**.

### Step 7: Create a Storage Credential and External Location
Configure granular storage access paths inside Databricks Catalog Explorer:
1.  In your Databricks workspace, go to the **Catalog** tab.
2.  Scroll down to **External Data** ➡️ **Storage Credentials** ➡️ **Create credential**.
    *   Name: `storage-credential-main`
    *   Authentication Type: **Azure Managed Identity**
    *   Enter the Access Connector Resource ID.
3.  Next, navigate to **External Locations** ➡️ **Create location**.
    *   Name: `external-location-sales`
    *   URL: `abfss://sales@stdatalakeucmain.dfs.core.windows.net/`
    *   Select Storage Credential: `storage-credential-main`
4.  Now, any user with permission can run `CREATE TABLE ... LOCATION 'abfss://sales...'` without needing storage keys.

### Step 8: Configure a Unity Catalog-Enabled Compute Cluster
To query and process Unity Catalog tables, views, and volumes, you must execute your code on a compute cluster configured with a compatible **Access Mode**:
1.  Navigate to the **Compute** section in the Databricks sidebar and click **Create compute**.
2.  **Critical Configuration:** Under the **Access Mode** dropdown, you must select one of the following Unity Catalog compatible options:
    *   **Shared (Recommended):** Multiple users can share this cluster. It fully enforces all row-level filters and column masks dynamically based on user identity. Ideal for production data warehousing and BI tool integrations.
    *   **Single User:** Dedicated strictly to one specific user’s security context. Supports full PySpark, Scala, and R execution environments.
3.  **Setup Gotcha:** Legacy clusters configured with the legacy **No Isolation Shared** access mode are *incompatible* with Unity Catalog and will throw permissions or name resolution errors if you attempt to query UC tables.
4.  Start your cluster and test connection by running:
    ```sql
    SELECT * FROM eastus_metastore.sales_schema.my_table;
    ```

---

## 9. Practical Debugging Scenario: Automated Lineage in Action

Lineage is a massive game-changer for production support and resolving data bugs. Consider this real-world scenario from the master class course:

### The Problem:
An analyst reports that a critical business KPI table in your Gold layer (`total_revenue`) is returning incorrect figures. You have only hours to resolve the bug, and the pipeline contains hundreds of tables.

### Traditional Imperative Debugging (Without Lineage):
Without a dynamic catalog, you have to open multiple Git repositories or grep notebooks to find where this Gold table reads from. You spend hours tracing the dependencies manually, leading to downtime.

### Modern Declarative Debugging (With Unity Catalog Lineage):
Using the Catalog Explorer, you open the Gold table, click the **Lineage** tab, and view the visual dependency map:

```
 ┌──────────────────────┐
 │    source.sales      │  (Raw Bronze Catalog Table)
 └──────────┬───────────┘
            │
 ┌──────────▼───────────┐
 │   silver.enr_sales   │  (Applies 5% markup: revenue * 1.05)
 └──────────┬───────────┘
            │
 ┌──────────▼───────────┐
 │   gold.total_revenue │  (Aggregates: sum(revenue) - ERROR DETECTED HERE)
 └──────────────────────┘
```

1.  **Immediate Visual Trace:** The lineage graph instantly shows that `gold.total_revenue` is populated from the Silver table `silver.enr_sales`, which is built from the Bronze table `source.sales`.
2.  **Downstream Column Trace:** By drilling down into column-level lineage, you see that the `revenue` column in Gold directly maps to the `revenue` calculation inside `silver.enr_sales`.
3.  **Root-Cause Isolation:** You examine `silver.enr_sales` and discover a developer accidentally multiplied the revenue by `1.50` instead of `1.05` in a recent update. 
4.  **Resolution:** You correct the Silver calculation and trigger an incremental pipeline refresh. You solved a complex issue in minutes instead of days.

---

## 10. Data Masking & Row-Level Filtering

Unity Catalog supports fine-grained Attribute-Based Access Control (ABAC) using inline SQL policies to enforce row filtering and column-level masking.

### Row-Level Filtering (Row Filters)
Restricts which rows a user can see based on security attributes, department tags, or region groups.

```sql
-- 1. Create a function that defines the security logic
CREATE FUNCTION sales_row_filter(store_id INT)
  RETURN IS_MEMBER('managers') OR store_id = 1;

-- 2. Bind the function to your table as a Row Filter
ALTER TABLE prod_catalog.sales.transactions
  ADD ROW FILTER sales_row_filter ON (store_id);
```

### Column-Level Masking (Column Masks)
Masks sensitive string values (e.g., PII like Credit Cards or Emails) depending on user role.

```sql
-- 1. Create a function that defines the masking logic
CREATE FUNCTION email_mask(email STRING)
  RETURN CASE WHEN IS_MEMBER('hr_department') THEN email ELSE 'REDACTED_EMAIL@***.com' END;

-- 2. Bind the function as a Column Mask
ALTER TABLE prod_catalog.hr.employees
  ALTER COLUMN email SET MASK email_mask;
```

---

## 11. The Five Pillars of Data Governance

To deploy Unity Catalog successfully at scale, architectures are audited against five central strategic pillars:

1.  **Data Quality:** Ensuring accuracy and validity (enforced via SDP/DLT **Expectations** and schema constraints).
2.  **Data Security:** Applying granular RBAC/ABAC models (enforced using **Row Filters**, **Column Masks**, and catalog-level privileges).
3.  **Data Management:** Governing technical file structures and storage lifecycle policies (managed vs. external assets).
4.  **Data Compliance:** Auditing queries and tracking structural lineage automatically for privacy regulations (e.g., GDPR, CCPA).
5.  **Data Stewardship:** Designating clear asset owners and catalog curators using Unity Catalog tags and metadata descriptions.

---

## 12. Unity Catalog Interview Questions

### Q1: What is the primary difference between Unity Catalog and the traditional default Hive Metastore?
**Answer:** 
The core difference is scope and governance abstraction. 
A **Hive Metastore** is scoped strictly to a single Databricks workspace. It does not natively support unified data lineage, granular row/column security, or volumes, and requires passing access keys/tokens directly inside notebooks to connect to cloud storage.
**Unity Catalog** acts as a **Global Metastore** that bridges governance across *multiple* workspaces in a cloud region. It enforces standardized SQL access controls (`GRANT` / `REVOKE`), manages lineage automatically across pipelines, supports row filtering, column masking, volumes (non-tabular files), and abstracts storage security through Storage Credentials, ensuring developers never access keys directly.

---

### Q2: Under Unity Catalog, what is the exact difference between a Managed Table and an External Table when you run `DROP TABLE`?
**Answer:** 
The difference lies entirely in cloud storage lifecycle management:
*   When you drop a **Managed Table**, Unity Catalog deletes **both** the table's schema definition in the metastore and all the underlying parquet files residing in your cloud storage bucket.
*   When you drop an **External Table**, Unity Catalog deletes **only** the schema reference inside the metastore. The physical data files in your cloud storage container are untouched, ensuring external systems can still access them.

---

### Q3: What are Volumes in Unity Catalog? When should you use a Volume instead of a Table? Explain the difference between Managed and External Volumes.
**Answer:** 
A **Volume** is a securable object inside Unity Catalog that represents a folder path in cloud storage, designed specifically for governing **non-tabular/raw files** (such as ML model weights, PDFs, ZIP archives, images, or audio files). 
You use a **Volume** instead of a table when the data data files do not fit standard row/column formats (tabular).
*   **Managed Volume:** Created inside the default schema storage location. If you drop the volume, both the metadata and the physical raw files in cloud storage are deleted.
*   **External Volume:** Points to a custom directory path in your external cloud bucket. Dropping it only removes the volume metadata reference in Databricks; the files in cloud storage remain intact.

---

### Q4: Explain the security handshake when Databricks reads a file from an External Location. How do Storage Credentials and External Locations fit in?
**Answer:** 
The security handshake is governed through decoupled securable abstractions:
1.  **Storage Credential:** Encapsulates a secure cloud identity (Azure Managed Identity or AWS IAM Role) that has direct read/write IAM permissions to your cloud storage container.
2.  **External Location:** Binds a specific cloud path URL (e.g., `s3://prod-bucket/transactions/`) to that **Storage Credential**.
3.  **Handshake:** When a user executes a query, Unity Catalog verifies that the user has the `SELECT` privilege on the table. It then delegates the read authorization to the Storage Credential, which assumes the cloud identity and retrieves the storage block. The developer is completely isolated from cloud access keys, SAS tokens, or credentials.

---

### Q5: Can you apply row filters and column masks to a View? If not, how do you enforce data masking on aggregated datasets in Gold layers?
**Answer:** 
No, you cannot apply row filters or column masks directly to **Views**. They can only be bound to physical **Tables**. 
To enforce data masking on aggregated datasets exposed via views:
1.  Apply the row filter and column mask policies directly to the underlying **Silver/Bronze source tables**.
2.  Define the Gold view on top of these secured source tables. 
3.  When a user queries the view, Unity Catalog dynamically evaluates the user's role against the underlying table masks, ensuring the resulting view output is masked correctly.

---

### Q6: What is a Metastore in Unity Catalog? Can multiple workspaces connect to the same Metastore? Are there regional limitations?
**Answer:** 
A Metastore is the top-level container for metadata in Unity Catalog. Yes, multiple Databricks workspaces can connect to the same metastore. This is how you achieve cross-workspace data sharing. 
*   **Regional Limitation:** A metastore is bound to a single cloud region (e.g., US East, Central India, Canada Central). Workspaces connecting to a metastore must reside in that same region to prevent cross-region network latency and satisfy data residency regulations.

---

### Q7: Explain the concept of Three-Level Namespaces. How does it improve catalog organization and security?
**Answer:** 
The three-level namespace refers to referencing a dataset by specifying its full hierarchy: `catalog.schema.table_or_view` (or `catalog.schema.volume`).
*   **Level 1 (Catalog):** Isolates environments (`dev`, `staging`, `prod`) or business divisions (`finance`, `marketing`).
*   **Level 2 (Schema):** Groups specific functional data areas (e.g., `sales`, `hr`).
*   **Level 3 (Asset):** The physical table, view, or volume.
This hierarchy improves security by allowing administrators to grant bulk permissions at higher levels (e.g., granting read access on an entire catalog to all senior analysts) which automatically cascades down to schemas and tables.

---

### Q8: How does Unity Catalog handle lineage tracking? Does it track lineage across different catalog structures, column levels, and dynamic views?
**Answer:** 
Unity Catalog automatically captures runtime table-level and column-level lineage for all queries executed on Databricks clusters (except for DBFS mounts or non-UC assets). 
It traces transformations across different catalogs, schemas, tables, and views. For example, if you create a Silver table by joining two Bronze tables, Unity Catalog tracks this dependency down to the column level. This lineage can be visualized in the Catalog Explorer or queried via metadata APIs for audits.

---

### Q9: What is row-level filtering and how is it defined? Give an example of a row filter function utilizing `is_member()`.
**Answer:** 
Row-level filtering limits row visibility based on query-time user properties. It is defined by creating a custom SQL user-defined function (UDF) that returns a boolean value, which is then bound to the table.
*Example:*
```sql
CREATE FUNCTION region_filter(region STRING)
  RETURN IS_MEMBER('admin_group') OR region = 'APAC';
  
ALTER TABLE prod.sales.orders ADD ROW FILTER region_filter ON (region);
```
If a query runs, only rows evaluating to `True` for that user are returned.

---

### Q10: What is column-level masking? Write a SQL snippet to mask a credit card column based on group membership.
**Answer:** 
Column-level masking dynamically redacts or replaces sensitive string column values based on user groups at query time.
*Example:*
```sql
CREATE FUNCTION ssn_mask(ssn STRING)
  RETURN CASE WHEN IS_MEMBER('hr_managers') THEN ssn ELSE 'XXX-XX-XXXX' END;
  
ALTER TABLE prod.hr.employees ALTER COLUMN ssn SET MASK ssn_mask;
```

---

### Q11: How do you migrate an existing external Delta table registered in Hive Metastore into Unity Catalog?
**Answer:** 
To migrate an external table:
1.  Ensure a **Storage Credential** and an **External Location** cover the storage path of the physical Delta table.
2.  Use the `SYNC` SQL command or register it as an external table inside Unity Catalog pointing to the cloud location:
    ```sql
    CREATE TABLE uc_catalog.silver_schema.sales
    USING DELTA
    LOCATION 'abfss://container@account.dfs.core.windows.net/path/to/table/';
    ```
This registers the metadata into Unity Catalog without copying or moving any physical data files.

---

### Q12: Why are traditional mount points (`dbutils.fs.mount`) discouraged in Unity Catalog? What should you use instead?
**Answer:** 
Traditional mounts are discouraged because they bypass Unity Catalog access controls and register storage paths directly to the workspace. This creates security loopholes where anyone in the workspace can read the storage root.
Instead, you should use **External Locations** (for managing tables and volumes) and **Volumes** (for direct raw file access). This ensures all storage reads/writes pass through Unity Catalog's security and lineage tracking APIs.
