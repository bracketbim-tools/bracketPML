# Copy a model from APS with Copy Foreign

> Step 2 of 3. Make an editable copy, assemble an MDB, and identify missing dependencies.

[1. Create the project](../administration/create-plant-project.md) · [2. Copy the model](../administration/plant-copy-model.md) · [3. Verify and open Model](../administration/plant-verify-model.md)

Before copying, confirm that **APS (AVEVA Plant Sample)** and **ACP (shared catalogues)** appear under **Foreign Projects** and that you can sign in to each source. Use the database names in your installation when they differ from the worked example.

## 1. Choose a transfer method

| If you need to | Admin operation | Result |
| --- | --- | --- |
| Edit a copy of an existing model | **Copy Foreign** | A local `DESI` database. Users with write access can edit it in the destination project. |
| Use a shared catalogue or related database | **Include** | Read-only access to the source database. |
| Start with an empty model | **Create… → Master DB** | A fresh `DESI` database. Create an MDB and add it to **Current**. |

This example copies one equipment database and uses **Include** for its direct dependencies. An existing model can reference catalogues, templates, and elements from other disciplines. Check the dependencies for the specific model you copy. [Copy and include databases](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871723.html)

## 2. Create the owning team and copy the database

Open **COD → Admin**. In **Manage → Teams → Create…**, create team `COD`. For a regular working account, check the user's membership in the team that owns the database. [Create teams](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871712.html)

Open **Manage → Database and Extracts → Copy Foreign** and complete the form.

| Field | Value in this example |
| --- | --- |
| **Foreign Projects** | `APS` |
| **Access Project as** | The **APS** user name and password |
| **Foreign Databases** | `EQUIPMENT/DESIGN-AREA01-A`, `DESI`, `DBNO 250164` |
| **Target Team** | `COD` |
| **Database Name** | `DESIGN-AREA01-A` |

Select **Apply**. In the project database list, check `COD/DESIGN-AREA01-A`, type `DESI`, status **LOCAL**, and number `250164`.

> **Checkpoint.** A copy retains the source `DBNO`. An MDB can contain only one database with a given number. For `250164`, add the local copy. [Copy rules](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871318.html)

## 3. Assemble the first MDB

1. Open **Manage → MDBs → Create…**. Create `/ALL` or open the existing MDB with **Modify…**.
2. Add `COD/DESIGN-AREA01-A` to **Current**. Place it first among the `DESI` databases so it is the working model database.
3. In the **Command Window**, run `Q MDB /ALL`. The copy should appear under **Current DBS**. [Create MDBs](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871727.html)

## 4. Identify missing dependencies

In the **Command Window**, run `CHECKOPTION PATCH OFF`, then `CHECKOPTION EXTERNAL CHECK` and `CHECK DBS COD/DESIGN-AREA01-A`. Look for warnings and the **External databases referenced** table in DICE. For unknown numbers, consult `LIST DBS` and the MDB in the source project. In our run, the initial check found **153 unresolved references** across four databases.

| Source | Database | DBNO | Purpose |
| --- | --- | --- | --- |
| ACP | `MASTER/EQUICATA` | 7014 | Equipment catalogue |
| APS | `EQUI/EQUITMPL` | 7015 | Templates and assemblies |
| APS | `PIPING/DESIGN-AREA01-A` | 250132 | Connected piping elements |
| APS | `PPROJECT/CATA` | 250193 | Project catalogue |

[DICE reports](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871837.html) · [How APS, AMS and ACP are organised](../administration/sample-projects.md)

[Next — include the dependencies and open Model](../administration/plant-verify-model.md)
