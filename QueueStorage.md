# Azure Queue Storage




## Create an Azure Queue Storage
To get a minimal setup in pace, then do the following:
1. Create a new Azure Storage account, 
   - name it **clouddebuggerstorage**
   - Primary service: **Azure Blob Storage**
   - Performance: **Standard**
   - Redundancy: **Locally-Redundant Storage (LRS)**
2. Create a new queue:
   - Name: **mystoragequeue**
3. Copy the URL to the queue for later use in this tool. 
4. Optionally, you can create an access policy for the queue, by doing the following
   - Click on the queue and then select **Settings** -> **Access policy**.
   - Click on add policy and then give it a name and give it the desired permissions.

![image](https://github.com/user-attachments/assets/dfc594d5-0c27-4dec-acc8-fb98a72134d3)






## Resources
* [Getting Started with Azure Queue Service in .NET](https://github.com/Azure-Samples/storage-queue-dotnet-getting-started)
* [Queue Storage REST API](https://learn.microsoft.com/en-us/rest/api/storageservices/queue-service-rest-api)

