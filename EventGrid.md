# Event Grid




### Creating an Event Grid resoure
Do the following steps to create a simple EventGrid for testing purposes.

1. Navigate to Event Grid in the Azure Portal.
2. To use the Event Grid tool, we need to create a Custom Event Topic.
   Under the basic tab:
   - Name: Give it a uniuqe name
   - Region: Choose the most appropriate region for the topic
   Under the Security tab:
   - Enable: Enable authentication using SAS keys
   Under the Advanced tab:
   - Event Schema: Choose either the **Cloud Event Schema** or **Event Grid Schema**.
   - Data residency type: Regional
3. Create the topic.

