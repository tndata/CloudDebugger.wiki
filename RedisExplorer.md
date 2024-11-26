# Redis Explorer

## Overview
Redis™ Explorer is a tool for reading and writing keys in an Azure Cache for Redis instance. It supports two authentication methods: Managed Identity and Access Keys.

## Using Access Key Authentication

### Steps:

1. **Create an Azure Cache for Redis Instance**:
   - Choose the **Basic Cache SKU** and select the smallest available size to minimize costs.
   - Under the **Advanced** section, enable **Access Keys Authentication**.

2. **Retrieve the Primary Connection String**:
   - Once the cache instance is created, navigate to **Settings -> Authentication -> Access Keys**.
   - Copy the **Primary connection string** and save it in a text editor for later use.

3. **Connect to Redis**:
   - Open the **Cloud Debugger**.
   - Navigate to **Redis -> Read and write keys to Redis** and enter the copied connection string.

4. **Add Keys to Redis**:
   - Input the key name, value, and expiration time.
   - Click **Add key to Redis**. Repeat this process to add more keys.

5. **Verify Key Expiration**:
   - Refresh or reload the page. You’ll see that the expiration time decreases, and the key will be automatically removed once the time expires.

## Using Managed Identity Authentication

### Steps:

1. **Create an Azure Cache for Redis Instance**:
   - For cost efficiency, select the **Basic Cache SKU** and the smallest cache size.
   - In the **Advanced** section, enable **Microsoft Entra Authentication**.

2. **Assign Managed Identity**:
   - Navigate to **Settings -> Authentication** in your Redis instance.
   Assign the appropriate user, managed identity, or service principal to connect to the Redis cache. Ensure this identity matches the one used by the Cloud Debugger.
   - Save the changes. The selected identity will appear under **Redis Users with Data Owner Access Policy**.

3. **Retrieve the Hostname**:
   - Go to the **Overview** page of your Redis instance and copy the **hostname** (e.g., `[mycachename].redis.cache.windows.net`) to a text editor.

4. **Connect to Redis**:
   - Open the **Cloud Debugger**.
   - Navigate to **Redis -> Read and write keys to Redis** and enter the hostname.

5. **Add Keys to Redis**:
   - Provide the key name, value, and expiration time.
   - Click **Add key to Redis** and repeat for multiple entries.

6. **Verify Key Expiration**:
   - Refresh the page to observe the expiration time countdown. Keys will be removed once their time is up.


_*Redis is a trademark of Redis Labs_