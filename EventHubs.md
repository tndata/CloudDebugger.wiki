# Event Hub 

## Overview
This tool consists of two tools: one tool to send events to an Azure Event Hub and one tool to consume events from an Event Hub.



## Setting up the Event Hub
Do the following steps to set up a sample Event Hub for testing purposes:
1. Open the Azure Portal and search for Event Hubs
2. Create a new Event Hub Namespace:
  - Give it a unique name
  - choose the basic pricing tier
  - Throughput Units: 1
3. Click on the create button to create it
4. Navigate to your newly created Event Hub

Having an Event Hub Namespace alone will not be useful. We need to fill it with one or more Event Hubs.

![image](https://github.com/user-attachments/assets/6c45940d-df46-4bb6-8de6-f828b0387ed4)

Do the following steps to create a new Event Hub.
1. click on the Create new Event Hub
  - Name: MyFirstEventHub
  - Partition count: 2
  - Cleanup policy: Delete, retention, 1 hour.
  - Capture: Turn off 
2. Click on the Create button.

Next, we must locate the connection string to our newly created Event Hub.
1. Navigate to the Event Hub you just created (not the Event Hub Namespace)
2. Navigate to Settings -> Shared access policies
3. You should see that no policies have been set up yet. If you see RootManageSharedAccessKey, then you are in the namespace and not the Event hub).
4. click on the Add button and create a policy that allows Send and Listen. 

![image](https://github.com/user-attachments/assets/c1913118-6571-4f4b-99bd-cb777af0d393)

5. Click on the policy and copy one of the connection strings.














