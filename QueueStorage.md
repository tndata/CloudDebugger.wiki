# Azure Queue Storage

## Overview
This tools allows you to send and receive messages from a given Azure Queue Storage queue.

## Setting Up Azure Queue Storage

To set up Azure Queue Storage for testing and development, follow these steps.

### Step 1: Create an Azure Storage Account

1. In the **Azure Portal**, search for and create a new **Storage Account**:
   - **Name**: Choose a unique name, e.g., `clouddebuggerstorage`
   - **Primary Service**: Select **Azure Blob Storage**
   - **Performance**: Choose **Standard**
   - **Redundancy**: Set to **Locally-Redundant Storage (LRS)** for cost-effective testing.
2. Click **Create** to finalize the setup.

### Step 2: Create a Queue

1. Within your newly created storage account, navigate to **Queues** and select **+ Queue** to create a new queue:
   - **Name**: Enter a unique name, e.g., `mystoragequeue`
2. Click **OK** to create the queue.

### Step 3: Retrieve the Queue URL

1. In the Azure portal, go to your storage account and select the queue you just created.
2. Copy the **URL** to the queue. This URL will be needed to connect your application to this queue.

### Step 4: Accessing the Queue

The tool supports two methods for authenticating access to Azure Queue Storage:

- **SAS Token**: Using a a Shared Access Signature (SAS) token with specific permissions.
- **Managed Identity**: Authenticate using a managed identity assigned.


#### Using a SAS Token for Queue Access
To create a SAS token with limited permissions for secure access:

1. In the **Azure Portal**, navigate to your **Storage Account**.
2. Under **Security + networking**, select **Shared access signature**.
3. Configure the SAS token settings:
   - **Allowed Services**: Select **Queue**.
   - **Allowed Resource Types**: Select **Service**, **Container**, and **Object**.
   - **Allowed Permissions**: Select **Read**, **Add**, and **Process Messages**.
   - **Expiry**: Set an expiration date and time for the SAS token.
4. Click **Generate SAS and connection string**.
5. Copy the **SAS Token** from the generated results.

   > **Note**: Always store the SAS token securely, as they grant specific access rights to the queue.

#### Using managed identity
1. Navigate to the queue
2. Click on Access Control (IAM)
3. Click on Add Roles assignments
4. Select one of the the relevant roles and assign it to the Cloud Debugger identity.
   - Storage Queue Data Contributor
   - Storage Queue Data Message Processor
   - Storage Queue Data Message Sender
   - Storage Queue Data Reader



## Resources
* [Getting Started with Azure Queue Service in .NET](https://github.com/Azure-Samples/storage-queue-dotnet-getting-started)
* [Queue Storage REST API](https://learn.microsoft.com/en-us/rest/api/storageservices/queue-service-rest-api)

