# Trigger Creation

Triggers in QoreApp define actions that are executed based on specific events. These triggers can be used to integrate external services, process data dynamically, and automate workflows. There are two main types of triggers:

1. [**Webhook Trigger**](#webhook-triggers) – Uses external services that allow registering webhooks, which trigger when certain events occur.

1. [**Event Function Trigger**](#event-function-triggers) –  Implements polling, meaning it periodically requests data from a service API and applies conditions to determine when an event should trigger.

<a id="webhook-triggers"></a>

## Common properties

### General metadata fields

  - `action` - unique name (e.g `custom-app-new-database-item-trigger`)
  - `display_name` - the display name for the trigger
  - `desc` - the description for the trigger
  - `short_desc` - the short version of description for the trigger
  - `app` - the app name specified during the [app creation](Qore-Custom-App#app-creation-basic-metadata)
  - `action_code` - the type of the action, for triggers should always be set to `EQoreAppActionCode.EVENT`

### **`get_example_event_data`** Function
This function provides an example of an event payload, showing what kind of data is expected when the trigger runs.

### **`event_info`** Object
Defines the structure of the trigger payload (meaning the data it returns)

Example: 

```typescript
  {
    event_info: {
      desc: "Data event",
      type: {
          type: "hash",
          fields: {
              name: {
                  type: "string",
                  display_name: "Event Name",
                  short_desc: "Event name",
                  desc: "Event name",
              },
              code: {
                  type: "int",
                  display_name: "Event Code",
                  short_desc: "Event code",
                  desc: "Event code",
              },
          },
      },
    },
  }
```

### **`options`** Object
Lists the fields (either mandatory or options) from the user when setting up the trigger. These fields define necessary parameters and are accessible via `context.opts`.

Example: 
```typescript
  {
    options: {
      databaseId: {
        desc: 'Database to check for new items'
        short_desc: 'Database to check for new items'
        display_name: 'Database Id'
        type: 'string',
        required: true,
      }
    }
  }
```

## Webhook based triggers

A Webhook Trigger registers a webhook with an external service, which sends event notifications when relevant changes occur. This is a push-based system, meaning the external service sends data to the webhook instead of the trigger actively fetching it.

### Key Components

- Webhook Registration (`webhook_register`): Registers a webhook with the external service. The function should return necessary details, such as a unique `id`, to be used later in deregistration.

- Webhook Deregistration (`webhook_deregister`): Removes the webhook when no longer needed, using the `id` or any other information return during webhook registration and retrieved from `regInfo`.

- Webhook Method (`webhook_method`): Defines the HTTP method (POST, GET, etc.) used by the webhook.

- Event Information (`event_info`): Defines the structure of received webhook data.

#### Additional properties

| Property         | Type    | Required | Description |
|-----------------|---------|----------|-------------|
| `webhook_auth`   | `int`   | No       | Defines webhook authentication requirements: <br> `0` - No authentication (`AUTH_NONE`) <br> `1` - Authentication required (`AUTH_REQUIRE_AUTH`). |
| `webhook_perms`  | `string[]` | No  | List of required permissions for authenticated users (only applicable if `webhook_auth = 1`). |
| `webhook_event_loc`  | `string` | No  | The location of the webhook event data in dot notation. |
| `webhook_echo_header`  | `string` | No  | The name of any header in the input request that should be echoed in the response |

### Examples

Github webhook registration example 

```typescript
{
    //...
    webhook_register: async (context, url) => {
    const token = context.conn_opts?.token;
    const owner = context.opts?.owner;
    const repo = context.opts?.repo;

    if (!token || !owner || !repo) {
      throw new Error(
        'The following options are required to register new repository issue event: token, owner, repo'
      );
    }

    const { data } = await QorusRequest.post<TGithubWebhookResponse>(
      {
        headers: {
          Authorization: `Bearer ${token}`,
        },
        data: {
          name: 'web',
          active: true,
          events: ['issues'],
          config: {
            url,
            content_type: 'json',
          },
        },
        path: `/repos/${owner}/${repo}/hooks`,
      },
      { url: ` https://api.github.com`, endpointId: 'Github' }
    );

    return { webhook: data };
  },
  webhook_deregister: async (context, _url, regInfo) => {
    const token = context.conn_opts?.token;
    const owner = context.opts?.owner;
    const repo = context.opts?.repo;
    const webhook = regInfo.webhook;

    if (!token || !owner || !repo || !webhook) {
      throw new Error(
        'The following options are required to deregister new repository issue event: token, owner, repo, webhook'
      );
    }
    const { webhook } = regInfo;

    await QorusRequest.deleteReq<any>(
      {
        headers: {
          Authorization: `Bearer ${token}`,
        },
        path: `/repos/${owner}/${repo}/hooks/${webhook.id}`,
      },
      { url: `https://api.github.com`, endpointId: 'Github' }
    );
  }
}
```

<a id="event-function-triggers"></a>

## Event function (polling) triggers

An **Event Function Trigger** continuously checks for new data by making API requests at intervals. This is a polling-based system, meaning it actively fetches data rather than waiting for external notifications.

### Key Components
- Polling Loop (`event_function`): Runs continuously in a loop, checking for new data until `should_stop()` is triggered.

- Custom Data Fetching: The trigger's logic for determining when an event should be fired is fully customizable.

- Rate Limiting & Polling Intervals: Implementing proper delays (e.g., `setTimeout`) helps prevent excessive API calls.

- Example Data (`get_example_event_data`): Provides sample event data for testing purposes.

### Best Practices for Rate Limiting

Polling too frequently can lead to API rate limits or excessive server load. To mitigate this:

- Introduce a delay between polling requests using:

```typescript
await new Promise((resolve) => setTimeout(resolve, 30_000)); // Waits 30 seconds
```

- Check API rate limits and adjust the polling interval accordingly.

- Store timestamps of the last processed event to avoid redundant API requests.

### Examples

```typescript
  {
    options: {
      databaseId: {
        desc: 'Database to check for new items'
        short_desc: 'Database to check for new items'
        display_name: 'Database Id'
        type: 'string',
        required: true,
      }
    }
    // ...
    event_function: async (context, update, should_stop) => {
      const token = context.conn_opts?.token;
      const databaseId = context.opts?.databaseId;

      if (!token || !databaseId) {
        throw new Error('Notion token and databaseId are required for new_database_item event');
      }

      try {
        let previousItem = await getLastCreatedDatabaseItem(token, databaseId);

        while (!should_stop()) {
          const latestItem = await getLastCreatedDatabaseItem(token, databaseId);
          if (previousItem?.id !== latestItem.id) {
            update(latestItem);
          }
          previousItem = latestItem;

          await new Promise((resolve) => setTimeout(resolve, 30_000));
        }
      } catch (error) {
        throw new Error('Error in new_database_item event_function');
      }
    }
  }
```

## Next Steps
* [[Actions]]
* [[Publishing]]