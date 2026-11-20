# Event Hub 

## Overview
The Event Hub toolset is designed to simplify interaction with Azure Event Hubs for testing, debugging, and monitoring event-driven systems. It provides two primary functionalities:

1. **Event Producer**: A tool that enables users to send events to an Azure Event Hub for testing purposes.
2. **Event Consumer**: A tool for consuming and monitoring events from an Event Hub.

These tools facilitate testing, monitoring, and debugging event-driven systems using Azure Event Hubs.

## Setting Up the Event Hub

First, we need to create an Event Hub Namespace, which is a logical container for one or more Event Hubs.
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
- Make sure to copy the connection string from the **Event Hub** level, not the namespace level.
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


## Consuming Events

The **Event Consumer** tool allows you to monitor and consume events from an Azure Event Hub, making it easy to debug and analyze the events flowing through your system. The tool reads events from two partitions and displays event details, allowing you to see the exact event data along with its metadata.

### How to Consume Events
Follow these steps to consume events from an Event Hub:

1. Navigate to the **Event Hub -> Consume Events From Event Hub** page.
2. Enter the **connection string** from the Event Hub, which you can retrieve through the Azure Portal (as shown in the setup steps).
3. Specify the **consumer group**. By default, this will be set to `"$Default"`, which is the Event Hub's default consumer group.
4. Click the **Consume Events** button.

### Reading behavior

The exercise is configured for two partitions. The consumer reads across the event hub, but the results page displays only partitions `0` and `1`; events from other partitions are not shown.

Each click starts reading at the earliest retained events. The tool does not save checkpoints, so repeated reads can display the same events. Consuming events does not delete them from the event hub.

The read ends when the SDK returns an empty event after its one-second maximum wait, or when the overall 30-second read limit is reached. Events already collected are displayed when the time limit is reached. This is a snapshot tool rather than a continuously updating monitor.

### What Happens Next?

Once you submit the form, the tool connects to the Event Hub using the provided connection string and consumer group and begins consuming events. The tool will display the following event details:

- **ContentType**: The type of content within the event.
- **CorrelationId**: A unique identifier used for tracking the flow of events across systems.
- **EnqueuedTime**: The time the event was enqueued in the Event Hub (in ISO 8601 format).
- **MessageId**: A unique identifier for the message.
- **PartitionKey**: The key that determines the partition where the event is stored.
- **SequenceNumber**: The unique number identifying the event sequence within the partition.
- **Offset**: The position of the event in the partition.

Events from different partitions are displayed in separate columns for easy comparison. Each event's body and metadata are presented for a detailed view of what was processed.

### Example Output

Here is a sample output of the **Event Consumer** tool:

#### Partition 0:
```text
Offset: 12345
PartitionId: 0

Event Details:
ContentType: application/json
CorrelationId: abc123
EnqueuedTime: 2024-10-10T14:35:22.000Z
MessageId: msg-1001
PartitionKey: order
SequenceNumber: 1001

Body: {"OrderId": 1001, "CustomerName": "Customer 1001"}

#### Partition 1:
Offset: 67890
PartitionId: 1

Event Details:
ContentType: application/json
CorrelationId: def456
EnqueuedTime: 2024-10-10T14:35:24.000Z
MessageId: msg-1002
PartitionKey: product
SequenceNumber: 1002

Body: {"ProductId": 1002, "ProductName": "Product 1002"}

```

This sample output shows events consumed from two partitions (Partition 0 and Partition 1), with each partition displaying its respective events and metadata. This tool shows the two first partitions.


