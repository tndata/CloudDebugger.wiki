# Event Grid




### Creating an Event Grid Resource
Follow these steps to create a simple Event Grid resource for testing purposes:

1. **Navigate to Event Grid** in the Azure Portal.
2. Create a **Custom Event Topic**:
   - Under the **Basics** tab:
     - **Name**: Enter a unique name for your topic.
     - **Region**: Select the most appropriate region for your topic.
   - Under the **Security** tab:
     - **Authentication**: Enable authentication using **SAS keys**.
   - Under the **Advanced** tab:
     - **Event Schema**: Choose either **Cloud Event Schema** or **Event Grid Schema**.
     - **Data Residency Type**: Select `Regional` for data residency.
3. Click **Create** to create the topic.
4. Once the topic is created, locate and copy the **Topic Endpoint** (e.g., `https://myeventgrid.swedencentral-1.eventgrid.azure.net/api/events`).
5. Go to **Settings** -> **Access Keys** and copy one of the access keys for later use.

