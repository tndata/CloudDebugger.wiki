# Event Hub 

## Overview
The Event Hub toolset is designed to simplify interaction with Azure Event Hubs for testing, debugging, and monitoring event-driven systems. It provides two primary functionalities:

1. **Event Producer**: A tool that enables users to send events to an Azure Event Hub for testing purposes.
2. **Event Consumer**: A tool for consuming and monitoring events from an Event Hub.

These tools facilitate testing, monitoring, and debugging event-driven systems using Azure Event Hubs.

## Setting Up the Event Hub

First we need to create an Event Hub Namespace. An Event Hub Namespace is a logical container for one or more Event Hubs.
Follow these steps to configure an Event Hub for testing purposes:

### Step 1: Create an Event Hub Namespace
1. Open the [Azure Portal](https://portal.azure.com) and search for **Event Hubs**.
2. Create a new Event Hub Namespace:
   - Choose a unique namespace name.
   - Select the **Basic** pricing tier for cost-efficient testing.
   - Set **Throughput Units** to 1.
3. Finalize the setup by clicking **Create**.
4. Navigate to your newly created Event Hub Namespace.

Having an Event Hub Namespace alone will not be sufficient. We need to create one or more Event Hubs within this namespace.

![image](https://github.com/user-attachments/assets/6c45940d-df46-4bb6-8de6-f828b0387ed4)

### Step 2: Create an Event Hub
1. Within the Event Hub Namespace, click **+ Event Hub** to create a new Event Hub.
   - **Name**: For example, `MyFirstEventHub`
   - **Partition count**: Set to 2 for balanced workload distribution.
   - **Cleanup policy**: Choose `Delete` and set the **Retention** period to 1 hour to avoid long-term data storage.
   - **Capture**: Disable capture if not needed.
2. Click **Create** to create the Event Hub.

### Step 3: Retrieve the Connection String
Next, we must locate the connection string for the newly created Event Hub:

1. In the Event Hub you've just created, navigate to **Settings** -> **Shared access policies**.
2. If no policies are available, create a new one:
   - Click **Add**.
   - Provide a name (e.g., `EventHubPolicy`).
   - Select permissions for **Send** and **Listen**.
3. After creating the policy, click on it to view and copy the connection string.

![image](https://github.com/user-attachments/assets/c1913118-6571-4f4b-99bd-cb777af0d393)

5. Click on the policy and copy one of the connection strings.


### Additional Notes
- Make sure to copy the connection string from the **Event Hub** level, not from the namespace level.
- The **Send** and **Listen** permissions are essential for the Event Sender and Event Consumer tools to interact with the Event Hub.

## Sending Events to the Event Hub


The **Event Sender** tool provides an intuitive interface to send test events to an Event Hub. Follow these steps:

1. Navigate to the **Event Hub -> Send Events to Event Hub** page.
2. Enter the **connection string** retrieved from the Event Hub in the previous step.
3. Input the **start number** for the events. This number helps track the event series.
4. Specify the **number of events** to be sent.
5. Click the **Send Events** button.


### What is Sent?

The tool alternates between sending two types of events: **EventHubOrderEvent** and **EventHubProductEvent**. These events are sent with a partition key, either `"order"` or `"product"`, ensuring balanced distribution across two partitions.

#### Event Types
- **EventHubOrderEvent**: Represents an order-related event.
  - Example:
    ```json
    {
      "OrderId": 1002,
      "CustomerName": "Customer 1002"
    }
    ```
  - Partition key: `"order"`
  
- **EventHubProductEvent**: Represents a product-related event.
  - Example:
    ```json
    {
      "ProductId": 1003,
      "ProductName": "Product 1003"
    }
    ```
  - Partition key: `"product"`

These events are serialized as JSON and sent to the Event Hub with different partition keys to simulate diverse event traffic in a production scenario. Events with even numbers are sent as `EventHubOrderEvent`, while events with odd numbers are sent as `EventHubProductEvent`.








