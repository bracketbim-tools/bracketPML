# Check references and open the new project in Model

> Step 3 of 3. Include dependencies, check the MDB with DICE, save, and sign in to E3D.

[1. Create the project](../administration/create-plant-project.md) · [2. Copy the model](../administration/plant-copy-model.md) · [3. Verify and open Model](../administration/plant-verify-model.md)

## 1. Include the databases from the DICE report

1. In **COD → Admin**, open **Manage → Database and Extracts → Include**.
2. Under **Foreign Projects**, select **APS**. Enter the credentials for that source under **Access Project as**. Include `EQUI/EQUITMPL`, `PIPING/DESIGN-AREA01-A`, and `PPROJECT/CATA`. When prompted to create the missing owning team for a selected database in **COD**, confirm it.
3. Select **ACP** and enter the **ACP** credentials. Include `MASTER/EQUICATA` and check its `DBNO 7014`.
4. In **Manage → MDBs**, open `/ALL` and add all four foreign databases to **Current**. Keep the local copy `COD/DESIGN-AREA01-A` first among the `DESI` databases. [Include foreign databases](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871723.html) · [MDB order](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871727.html)

## 2. Verify membership and rerun DICE

Run `Q MDB /ALL` in the **Command Window**. Compare your results with the order verified in COD.

| Position | Database | Type | Access |
| --- | --- | --- | --- |
| 1 | `COD/DESIGN-AREA01-A` | DESI | Local copy |
| 2 | `EQUI/EQUITMPL` | DESI | Foreign, APS |
| 3 | `PIPING/DESIGN-AREA01-A` | DESI | Foreign, APS |
| 4 | `PPROJECT/CATA` | CATA | Foreign, APS |
| 5 | `MASTER/EQUICATA` | CATA | Foreign, ACP |

Rerun `CHECK DBS COD/DESIGN-AREA01-A` with `CHECKOPTION EXTERNAL CHECK` enabled. In our run, DICE found no structural errors and resolved **all 153 direct external references without warnings**. This result is for equipment database `250164`. If you also need to work with the included piping database, check its own dependencies separately. [Checking external references](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871830.html)

## 3. Save the configuration and open Model

1. In **COD → Admin**, run `SAVEWORK`.
2. In **E3D Design**, select project **COD** and MDB **ALL**. Sign in as a **COD** user and select **Model**.
3. Verify the title `COD | ALL | Model - AVEVA E3D Design`. Find your equipment in the model tree and display an element in 3D. To check write access, confirm that the intended user can edit an element in the local database.

> **Verified on 2 December 2026.** The copied model opened in E3D Design 3.1.12 with the destination project, MDB `ALL` and module Model.

## If you get stuck

| What you see | Where to check |
| --- | --- |
| **COD** is missing from the list | Check the three system files, wizard registration, and Admin sign-on. |
| **ALL** is missing from **COD** | Open `/ALL` in Admin, check `Q MDB /ALL`, and verify that the configuration was saved. |
| The database is visible but an element is read-only | Check that the selected element belongs to the local copy and that the intended user has write access. |
| An element opens with an error or geometry is missing | Rerun DICE for that database. Check the DB numbers, sources, and the order in **Current**. |

[Select an MDB in E3D](https://help.aveva.com/AVEVA_E3D_Design/2.1/PDMSMRM/PDMSMRM3.3.3.html) · [Administration overview](../administration/project-setup.md)
