# Azure Queue Storage

## Overview

Azure Queue Storage provides a reliable messaging solution for cloud-based applications. It is designed for storing large numbers of messages that can be accessed from anywhere via authenticated calls. This tools allows you to send and receive messages from a given queue.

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

The tool supports three main methods for authenticating access to Azure Queue Storage:

- **Access Keys**: Directly use the primary or secondary access keys for the storage account.
- **SAS Token**: Generate a Shared Access Signature (SAS) token with specific permissions.
- **Managed Identity**: Authenticate using Azure Active Directory (AAD) with a managed identity assigned to the application or service.

#### Retrieve Access Keys

To connect to Azure Queue Storage using access keys:

1. In the **Azure Portal**, navigate to your **Storage Account**.
2. Under **Security + networking**, select **Access keys**.
3. Copy the **Key1** or **Key2** connection string. This string includes both the account name and the access key.

   > **Note**: Store access keys securely, as they provide full access to your storage account.


#### Generate a SAS Token for Queue Access
To create a SAS token with limited permissions for secure access:

1. In the **Azure Portal**, navigate to your **Storage Account**.
2. Under **Security + networking**, select **Shared access signature**.
3. Configure the SAS token settings:
   - **Allowed Services**: Select **Queue**.
   - **Allowed Resource Types**: Select **Service**, **Container**, and **Object**.
   - **Allowed Permissions**: Select **Read**, **Add**, and **Process Messages**.
   - **Expiry**: Set an expiration date and time for the SAS token.
4. Click **Generate SAS and connection string**.
5. Copy either the **Connection String** or the **Queue Service SAS URL** from the generated results. Both of these contain the necessary information to connect to the queue securely:
   - The **Connection String** is typically used in configuration files or applications that require a full connection string format.
   - The **Queue Service SAS URL** is a pre-formatted URL that can be used directly to access the queue.

   > **Note**: Always store the SAS token and connection details securely, as they grant specific access rights to the queue.


## Resources
* [Getting Started with Azure Queue Service in .NET](https://github.com/Azure-Samples/storage-queue-dotnet-getting-started)
* [Queue Storage REST API](https://learn.microsoft.com/en-us/rest/api/storageservices/queue-service-rest-api)

