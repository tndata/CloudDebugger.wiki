### Create a user delegation SAS token






### How to get this tool to work:
1. Create a storage account (default name clouddebuggerstorage)
2. Create a blob container (default name clouddebugger)
3. In the container, upload a text file (default name MyBlob.txt)
4. The CloudDebugger must have one of these roles set on the storage account level:
   * Contributor
   * Storage Account Contributor
   * Storage Blob Data Contributor
   * Storage Blob Data Owner
   * Storage Blob Data Reader
   * Storage Blob Delegator

   To do this, add a role assignment on the storage account and assign one of the roles above to the identity of the cloud debugger.

5. After you get a token back, you can then append the token to the blob URL to access it.

### Resources
* [Create an account SAS with .NET](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-sas-create-dotnet)
* [Create a user delegation SAS for a container or blob with .NET](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blob-user-delegation-sas-create-dotnet)
* [Announcing user delegation SAS tokens preview for Azure Storage Blobs](https://azure.microsoft.com/fr-fr/blog/announcing-user-delegation-sas-tokens-preview-for-azure-storage-blobs/)