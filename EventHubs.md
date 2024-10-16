# Event Hub 

## Overview
The Event Hub toolset consists of two main utilities:

1. **Event Sender**: A tool to send events to an Azure Event Hub.
2. **Event Consumer**: A tool to consume and monitor events from an Event Hub.

These tools facilitate testing, monitoring, and debugging event-driven systems using Azure Event Hubs.


## Setting Up the Event Hub

Follow these steps to set up a sample Event Hub for testing purposes:

### Step 1: Create an Event Hub Namespace
1. Open the [Azure Portal](https://portal.azure.com) and search for **Event Hubs**.
2. Create a new Event Hub Namespace:
   - Give it a unique name.
   - Choose the **Basic** pricing tier.
   - Set **Throughput Units** to 1.
3. Click the **Create** button to finalize the creation.
4. Navigate to your newly created Event Hub Namespace.

Having an Event Hub Namespace alone will not be sufficient. We need to create one or more Event Hubs within this namespace.


![image](https://github.com/user-attachments/assets/6c45940d-df46-4bb6-8de6-f828b0387ed4)

### Step 2: Create an Event Hub
1. Click on **+ Event Hub** within your Event Hub Namespace.
   - **Name**: `MyFirstEventHub`
   - **Partition count**: 2
   - **Cleanup policy**: Set to `Delete`, and set the **Retention** period to 1 hour.
   - **Capture**: Turn off.
2. Click on the **Create** button.

### Step 3: Retrieve the Connection String
Next, we must locate the connection string for the newly created Event Hub:

1. Navigate to the Event Hub you just created (not the Event Hub Namespace).
2. Go to **Settings** -> **Shared access policies**.
3. If no policies are set up yet, create one:
   - Click the **Add** button.
   - Name the policy (e.g., `EventHubPolicy`).
   - Set the policy permissions to **Send** and **Listen**.
4. Click on the created policy and copy one of the connection strings.

![image](https://github.com/user-attachments/assets/c1913118-6571-4f4b-99bd-cb777af0d393)

5. Click on the policy and copy one of the connection strings.


### Additional Notes
- Make sure to copy the connection string from the **Event Hub** level, not from the namespace level.
- The **Send** and **Listen** permissions are essential for the Event Sender and Event Consumer tools to interact with the Event Hub.



## Sending events to the Event Hub
Do the following to send events to your Event hub
1. Navigate to the **Event Hub -> Send Events to Event Hub **tool and then enter the **connection string** you copied earlier.
2. Enter the start number for the events to send
3. Enter the number of events to send
4. Press the Send Events Button.










