# How the standard APS and AMS projects are organised

> Compare the Plant and Marine samples, understand database types and choose what to reuse.

APS (AVEVA Plant Sample) groups model databases, catalogues, drawings, schematics and engineering data by discipline and area. AMS (AVEVA Marine Sample) groups hull structure, outfitting, assembly planning, drawings, and marine analysis. ACP supplies shared catalogue data. An APS or AMS MDB may reference an external ACP database.

The E3D 3.1.12 samples examined through Administration 2.1.0.0 contained 288 database records, six MDBs and 50 teams in APS, and 148 database records, one MDB and 32 teams in AMS. For `/ALL`, APS had 167 current and three deferred databases, and AMS had 147 current and one deferred. These counts describe the checked installation.

[Worked example — copy an APS equipment model](../administration/plant-copy-model.md)

| Type | What it normally holds | Example from the samples |
| --- | --- | --- |
| `DESI` | Model hierarchy, geometry, templates or Model application data. | AMS `ASSEMBLY/ASSY` is described as hull and outfit assembly planning. |
| `CATA` | Catalogue components, specifications and materials. | APS `CABLE/CATA-A` is a sample cabling catalogue. AMS `MPROJECT/CATA` is described as project catalogues, specifications and hull manufacturing material. |
| `DICT` | Lexicon definitions such as UDAs and UDETs. | APS `PPROJECT/DICT` is a project dictionary. |
| `PROP` | Material or component properties that can be referenced by catalogues. | APS `CABLE/PROP-A` is a cabling properties database. |
| `PADD`, `ISOD` | Draw/Draft drawings and libraries, or piping isometrics and spool drawings. | AMS `DRAFT/DESDRG` is a Marine drawing database. |
| `SCHE`, `ENGI` | Schematics or engineering data. | APS `SAMPLE/ENGITAGS` is described as engineering tags. |
| `ALYS` | Marine engineering analysis data. | AMS `HULLSTRUC/ANALYSIS` is described as mass properties calculations. |

An MDB defines which bases are available and in what order. Current databases are open for the session, while deferred databases can be brought in when required. An inventory records `TEAM/DB`, the database type, `DBNO`, origin, a description and MDB membership. Description text comes from Admin and can be blank. Cross-database dependencies and actual elements need targeted checks in the appropriate module.

When reusing data, start with the discipline and a specific catalogue. Check the `DBNO`, required dictionary, properties, and specifications before adding it. In this installation, 46 database numbers appeared in both `/ALL` lists. Three of them described databases with different names or types. One MDB can contain only one database with a given number. Use the supported foreign database operations in Admin.

[AVEVA database types](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871669.html) · [Create MDBs](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871727.html) · [Include and Copy Foreign Databases](https://help.aveva.com/AVEVA_Administration/2.1/content/en/871723.html)
