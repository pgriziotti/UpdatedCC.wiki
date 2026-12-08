# Scale
If you need to scale the app for large number of users(greater than 200K), please follow the below steps.

## 1. Create new Storage Account for Durable function.

> ⚠️ **Updated for 6.0.** This fork's storage accounts use `allowSharedKeyAccess: false` —
> access keys are disabled, so the original "copy the key1 connection string" steps no longer
> work on this architecture. Use the identity-based configuration below instead.

1. Find and goto the resource group which is used for the Company Communicator app deployment.
1. Click on **+ Create**.
1. Then, search for **Storage Account** and click on **Create**.
1. Now, fill in the fields such as **Storage account name** and click on **Review + Create**.
1. Once the resource is created, then goto the new Storage Account's **Configuration** blade and
   set **Allow storage account key access** to **Disabled** (matches the rest of this
   deployment's identity-only access model).
1. Goto the new Storage Account's **Access Control (IAM)** blade and add a role assignment for
   the `*-prep-function`'s **managed identity** (System assigned identity, found on the
   `*-prep-function` App Service's **Identity** blade) with roles: **Storage Blob Data
   Contributor**, **Storage Table Data Contributor**, and **Storage Queue Data Contributor**.
1. Now, goto the Company Communicator `*-prep-function` and click on **Configuration**.
1. Add/update the app setting **`AzureWebJobsStorage__accountName`** (identity-based
   configuration — not a connection string) with the new storage account's **name** (not a
   key or connection string).
1. Click on **Save** to commit changes, then restart the `*-prep-function` app.

    > Please make sure to keep the below value less than 50rps, as going over this rate can get the bot blocked.
     ```
        "serviceBus": {
        "messageHandlerOptions": {
            "maxConcurrentCalls": 30
        }
        }
    ```



