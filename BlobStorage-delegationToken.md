### Create a user delegation SAS token
This tool demonstrates how to generate a **User Delegation SAS (Shared Access Signature) token** for an Azure Blob using Azure Active Directory (Azure AD) authentication. A SAS token grants limited access to Azure Storage resources without exposing your storage account key.




### How to get this tool to work:

1. **Create a Storage Account**  
   Create a storage account in Azure (default name: `clouddebuggerstorage`).

2. **Create a Blob Container**  
   In your storage account, create a blob container (default name: `clouddebugger`).

3. **Upload a Blob**  
   Upload a blob (default name: `MyBlob.txt`) into the container for testing purposes.

4. **Assign Roles to the Cloud Debugger**  
   The tool requires specific roles to access the storage account. Assign one of the following roles at the **storage account level** to the identity running this tool:
   - **Contributor**
   - **Storage Account Contributor**
   - **Storage Blob Data Contributor**
   - **Storage Blob Data Owner**
   - **Storage Blob Data Reader**
   - **Storage Blob Delegator**

   To assign a role, navigate to the **Access Control (IAM)** section of your storage account in the Azure Portal, and add a **role assignment** to the cloud debugger identity.

5. **Generate the SAS Token**  
   Once the tool successfully runs, a **SAS token** will be generated. You can append this token to the blob URL to gain secure, time-limited access to the blob.

   Example format for the Blob URL with the SAS token:  
   `https://clouddebuggerstorage.blob.core.windows.net/clouddebugger/MyBlob.txt?<SASToken>`


### Resources
* [User Delegation SAS Tokens In Azure Explained](https://nestenius.se/azure/user-delegation-sas-tokens-in-azure-explained/)
* [Create an account SAS with .NET](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-sas-create-dotnet)
* [Create a user delegation SAS for a container or blob with .NET](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-user-delegation-sas-create-dotnet)
* [Announcing user delegation SAS tokens preview for Azure Storage Blobs](https://azure.microsoft.com/fr-fr/blog/announcing-user-delegation-sas-tokens-preview-for-azure-storage-blobs/)