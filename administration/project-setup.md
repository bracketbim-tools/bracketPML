# Set up a project in AVEVA Administration 2.1

> What Admin manages and how to build a new project with selected databases from existing projects.

**Status:** the read-only inventory was verified in AVEVA Administration 2.1.0.0 in TTY mode. The COD Plant project was also verified from creation through opening the copied equipment model in E3D Design 3.1.12.

[Follow the verified Plant project walkthrough](../administration/create-plant-project.md)

## What Admin manages

The Administration launcher opens the applications for configuring an AVEVA project. In the **Admin** module, the System database records the project definition. Teams own databases, users gain access through teams and access controls, and a **Multiple Database (MDB)** defines the set and order of databases available in a working session. A database (`DB`) holds data such as the model, catalogue or dictionary. An MDB can also contain deferred databases. The **Manage** tab provides the main tools for teams, users, databases and MDBs. Stamps identify sets of database sessions. [Project administration](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871664.html) · [Creating MDBs](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871727.html)

## Create a new project

1. At sign-on, open **New Project** to start the Project Creation Wizard. Enter a unique project code, an ID and a directory for the new project. Choose Plant or Marine to suit the required data and verify the target product and database format before bringing existing data over. [Project Creation Wizard](https://help.aveva.com/AVEVA_Administration/2.1/content/en/872453.html)
2. In Admin, set up teams and the new project's own databases, give users the access they need, then assemble the MDBs. **Home → Export Config / Import Config** can reuse administration definitions such as teams, DBs, MDBs and access controls. Geometry and catalogue contents are handled through database operations. Review the spreadsheet before import, especially users, credentials and foreign database rows. [Recommended setup order](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871706.html) · [Configuration transfer](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871788.html)
3. In the target product, open the new project with its intended MDB. Check that the required databases, catalogues and dictionaries resolve and that a normal user can access the intended content.

## Reuse two existing projects

Start with a separate target project. Make a list of databases from both sources, with source project, `TEAM/DB`, database type, DB number (`DBNO`), owning team, dependencies and target MDB. Decide how each database will be used.

| Operation | What it gives you | What to verify |
| --- | --- | --- |
| **Include** a foreign database | Read-only access to a source database, commonly a shared catalogue. | The source remains reachable, owning teams exist, and the target has no name or DB number conflict. |
| **Copy Foreign** | A separate database copy in the target project with the original DB number. | An MDB can contain only one database with a given `DBNO`. Protected databases, extracts and databases that own extracts have copy restrictions. |
| **Reconfigure** | Transfer selected data or rework database references where needed. | Product compatibility, cross-database references and the required access. Test separately when model data depends on a catalogue in another DB. |

Use Administration's database operations for live databases. Check each source's format in the installed products before combining a Plant sample and a Marine sample. A practical first test uses a new Plant project with one writable local model DB and one required catalogue from the Plant sample. Check the catalogue references in the target MDB before considering individual Marine databases. [Foreign databases](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871723.html) · [Copy rules](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871318.html) · [Transferring data between projects](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871255.html)

AVEVA also documents **Project → Replicate → Project data to a directory** for replicating one project. It can require locking the source project. Selective inclusion or copying is the relevant path when you need databases from two sources. [Project replication](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871808.html)

## Start with an inventory

In **Admin**, use `LIST DBS`, `LIST MDBS` and `LIST TEAMS` to record the project, database numbers and current or deferred MDB membership. In a local TTY run on the Plant sample, all three commands returned results. `Q MDB /ALL` independently returned the same database membership and order as the `/ALL` entry in `LIST MDBS`. The session closed with `FINISH`. `LIST TEAMS` also reveals team members, so use aggregate counts in shared reports. [LIST command reference](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871350.html) · [Admin query reference](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871233.html)

In the graphical Admin, the counters under **Manage → Database and Extracts**, **MDBs** and **Teams** matched the command results. Use these panels to check the totals for your project.
