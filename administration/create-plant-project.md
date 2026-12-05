# Create a Plant project in AVEVA Administration

> Step 1 of 3. Register a project, fill in the wizard fields, and verify that it opens in Admin.

This walkthrough follows the successful `COD` project on **AVEVA Administration 2.1.0.0** and **E3D Design 3.1.12**. It copies one equipment model from the APS sample project. The four wizard screenshots come from our installation and show `BRB` from a separate run. The text gives the values used for the verified `COD` example.

[1. Create the project](../administration/create-plant-project.md) · [2. Copy the model](../administration/plant-copy-model.md) · [3. Verify and open Model](../administration/plant-verify-model.md)

## 1. Choose a code and a directory

Open **New Project** in **AVEVA Administration**. The **User** and **Password** fields on the start screen are sign-on fields. The new project's first account is set in **Details**.

![Our Project Creation Wizard screenshot showing the Plant option](../assets/administration/brb-wizard.png)

| Field | What to enter |
| --- | --- |
| **Project** | An identifier such as `COD`. Use up to eight Latin letters or digits. |
| **Code** | An unused three-letter code, such as `COD`. |
| **Address** | Choose a fresh directory without spaces for your project. |
| **Project Type** | Select **Plant**. **AVEVA Marine 12.1 Format** applies to Marine projects. |

The verified run used this address.

```text
C:\Users\Public\Documents\AVEVA\Projects\E3D3.1\COD
```

Open **Existing Projects…**, select **Filter By → Code**, and search for your chosen code. If it is taken, choose another code. Select **Cancel** to return to the wizard.

![Our Existing Projects screenshot showing the filter and Code column](../assets/administration/brb-existing.png)

## 2. Enter the project details

![Our Project Details screenshot with the password fields blank](../assets/administration/brb-details.png)

| Field in **Details…** | What to enter |
| --- | --- |
| **Number** | A project number, such as `COD`. |
| **Name** | A display name, such as `GPT Codex`. |
| **Description** | A short description of the project's purpose. |
| **Message** | Leave it blank or add a message for project users. |
| **Free User Name** | The new project's first administrator account. Use it to sign in after creation. |
| **Free User Password** and **Confirm** | Set your own password and enter it again. |

Select **OK**. In **Project Variables…**, check that `COD000` and the working folders `CODMAC`, `CODISO`, `CODPIC`, and `CODDFLTS` are under the chosen root. For this local project, leave **Extra Project Areas** at `0` and **Additional Script** blank.

![Our Project Variables screenshot showing the work folders, Extra Project Areas, and Additional Script](../assets/administration/brb-variables.png)

## 3. Create the project and verify sign-on

1. Return to the main form, check the code, path, and **Plant**, then select **Create…**.
2. Confirm that `codsys`, `codcom`, and `codmis` appear in `cod000`.
3. Reopen Administration, select `COD`, and enter **Admin** with the account created in the wizard.

> **Checkpoint.** The Admin window title shows project `COD`. You can now configure teams, databases, and MDBs.

If the wizard exits with files missing, note the error and check **Existing Projects**. Use a fresh directory for a retry. In one automated attempt, `codsys` and `codcom` appeared before the wizard crashed ahead of registration. The successful run produced all three files and opened Admin. [AVEVA wizard reference](https://help.aveva.com/AVEVA_Administration/2.1/content/en/872453.html)

[Next — copy a model from APS](../administration/plant-copy-model.md)
