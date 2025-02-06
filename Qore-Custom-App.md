# App Creation

## Overview

Here will be described the fundamentals of creating a **Qore Custom App** using the TypeScript toolkit provided by Qore Technologies. This will allow you to define an app, configure its metadata, and connect **Actions** and **Triggers** so it can be used in the Qorus Integration Engine (QIE).
## What is a Qore Custom App?

A **Qore Custom App** is a self-contained module that:
- Defines **Actions** (tasks your app can perform).
- Defines **Triggers** (events or webhooks your app listens to).
- Specifies **configuration** for REST APIs, OAuth credentials, or other necessary integration details.

When deployed to the Qorus Integration Engine, your app becomes accessible as a standard component, allowing you to streamline or automate various workflows.

## Basic Steps for Creating a Qore Custom App

There are three main parts of the app that have to be configured before publishing:
- [Basic Metadata](#basic-metadata)
- [Auth (rest params) configuration](#rest-config)
- [Actions & Triggers](#actions-triggers)

All these parts together form an object that you will pass to `QoreAppCreator.createApp()` from `@qoretechnologies/ts-toolkit` to ensure correct typing and prevent errors.

## In Detail

<a id="basic-metadata"></a>
### Basic metadata

Basic metadata contains fields that describe your app. Here’s an example:

```ts
  {
    name: 'Custom-app',
    display_name: 'Testing External App',
    desc: 'This is a custom testing app',
    short_desc: 'External testing app',

    logo: 'base64string'
    logo_file_name: 'test.svg',
    logo_mime_type: 'image/svg+xml'
  }
```
<a id="app-creation-basic-metadata"></a>

> **Note:**
> - `name` - is a unique app id that you would use to specify in actions and\or triggers;
> - `display_name` - is a name shown in the UI;
> - `desc` and `short_desc` - are app descriptions;
> - `logo` - is a base 64 string of an svg image;
 

---

These fields would give you a result similar to this:

![app-preview](/images/app-preview.png)

<a id="rest-config"></a>

---

### Basic swagger metadata

In case the app actions would be taken from an open-api scehma, one should be provided like in the example:

```typescript
{
  swagger: 'schemas/app.swagger.json'
}
```

Apart from schema additional swagger options can be provided:

| Field                        | Type         | Optional | Description                                                                                                                                                                                                                           |
|-----------------------------|--------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **swagger**                 | `string`     | Yes      | A location to a Swagger 2.0 (OpenAPI 2.0) schema.                                                                                                                                                                                    |
| **swagger_options**         | `object`     | Yes      | An optional hash of Swagger parsing options. The main option is:<br> &bull; **parse_flags**: `-1` (turns on all lax parsing options) or `128` (LM_ACCEPT_QUERY_OBJECTS = accept `"object"` as a valid type for query parameters).       |
| **swagger_paths**           | `string[]`   | Yes      | A list of Swagger paths to build an optimized schema.                                                                                                                                                                                |
| **swagger_utc_dates**       | `boolean`    | Yes      | If true, date/time values should be serialized in UTC as Swagger query arguments.                                                                                                                                                    |
| **swagger_query_date_format** | `string`   | Yes      | The date format to use when serializing Swagger query date arguments.                                                                                                                                                                 |

> **Note:** to learn more about swagger action and app creation - visit  **[Actions](Actions#swagger-schema-actions)**

### REST Configuration

- [Overview](#rest-examples)
- [Examples](#rest-overview)


Many QoreApps require communicating with external services via HTTP/REST. If your app needs to:
- Make authenticated requests (e.g., OAuth2), or
- Manage Bearer tokens automatically, or
- Configure custom headers/proxies/SSL,

you can specify a `rest` configuration object in your app definition. This object tells Qorus how to handle **authentication**, **request serialization**, **connection management**, and more.

> **Note**: If your integration requires OAuth2, you should configure the appropriate grant type (e.g., `authorization_code`, `client_credentials`, `password`) and the necessary client credentials or tokens.

---

<a id="rest-overview"></a>
#### Overview

| Field                           | Type                            | Optional | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|--------------------------------|---------------------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **content_encoding**            | `TQoreRestContentEncoding`      | Yes      | Use to encode message bodies when sending: "gzip", "bzip2", "deflate", "identity".                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **data**                        | `TQoreRestData`                 | No       | Set to specify message body serialization: "auto" (the default, meaning JSON), "json", "yaml", "rawxml", "xml", "url", "text", "bin".                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **disable_automatic_pings**     | `boolean`                       | Yes      | Set to disable automatic pings; for rate-limited, metered, or other connections that should not be pinged regularly (default: false).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **encode_chars**                | `string`                        | Yes      | A set of additional characters to subject to percent encoding in URLs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **headers**                     | `Record<string, string>`        | Yes      | An optional data object of headers to send with every request.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **oauth2_alt_url_subst**        | `Record<string, any>`           | Yes      | No docstring provided.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **oauth2_auth_args**            | `Record<string, any>`           | Yes      | An optional data object with arguments to be serialized as query parameters in the request to the `oauth2_auth_url` for the `authorization_code` grant type.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **oauth2_auth_url**             | `string`                        | No       | The OAuth2 authorization URL for the `authorization_code` grant type; ignored if the `token` option is set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **oauth2_auto_refresh**         | `boolean`                       | Yes      | If OAuth2 tokens should be automatically refreshed (default: true).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **oauth2_client_id**            | `string`                        | Yes      | The OAuth2 client ID; ignored if the `token` option is set; this should be for an OAuth2 client associated with Qorus.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **oauth2_client_secret**        | `string \| 'auto'`              | Yes      | The OAuth2 client secret; ignored if the `token` option is set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **oauth2_grant_type**           | `TQoreRestOauth2GrantType`      | No       | The OAuth2 grant type; ignored if the `token` option is set. Possible values include:<br>- **authorization_code**: requires `oauth2_client_id`, `oauth2_client_secret`, `oauth2_auth_url`, as well as `oauth2_token_url` (note that this grant type cannot be fully handled automatically; it requires external code to redirect the user to the authentication server and then update the connection with the retrieved token).<br>- **client_credentials**: requires `oauth2_client_id`, `oauth2_client_secret`, and `oauth2_token_url`.<br>- **password**: requires a username, password, `oauth2_client_id`, `oauth2_client_secret`, and `oauth2_token_url`. |
| **oauth2_redirect_url**         | `string`                        | Yes      | The OAuth2 redirect URL for the `authorization_code` grant type; ignored if the `token` option is set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **oauth2_refresh_token**        | `string`                        | Yes      | An OAuth2 refresh token (complements option `token`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **oauth2_scopes**               | `string[]`                      | Yes      | A list of OAuth2 scopes to request; ignored if the `token` option is set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **oauth2_token_args**           | `Record<string, any>`           | Yes      | Extra arguments for OAuth2 token requests to `oauth2_token_url`; if this option is set as well as `oauth2_alt_token_url`, then the `oauth2_token_url` value will be added to this as well when the request is made to the `oauth2_alt_token_url`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **oauth2_token_auth_secret_only** | `boolean`                    | Yes      | Use basic authorization with the client secret only when making token requests.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **oauth2_token_url**            | `string`                        | No       | The token URL for OAuth2 flows; ignored if the `token` option is set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **oauth2_token_use_basic_auth** | `boolean`                       | Yes      | Use basic auth when making token requests with the `client_id` and `client_secret`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **password**                    | `string`                        | Yes      | The password for authentication; do not use with an OAuth2 config.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **ping_method**                 | `string`                        | Yes      | The HTTP method to use for pings.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **ping_path**                   | `string`                        | Yes      | No docstring provided.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **ping_headers**                | `Record<string, string>`        | Yes      | Any HTTP headers to send with pings.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **ping_body**                   | `any`                           | Yes      | The message body to send with pings.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **proxy**                       | `string`                        | Yes      | The proxy URL for connecting through a proxy.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| **ssl_cert_data**               | `string`                        | Yes      | A PEM-encoded string for an X.509 client certificate.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| **ssl_key_data**                | `string`                        | Yes      | A PEM-encoded string for an X.509 client key.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| **ssl_verify_cert**             | `boolean`                       | Yes      | If true, then server certificates will only be accepted if they pass verification.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **token**                       | `string`                        | Yes      | Any bearer token to use for the connection; will be passed as `Authorization: Bearer ...` in request headers; conflicts with username and password options or authentication credentials in the URL. If this option is set, then any OAuth2 options are ignored.                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **token_type**                  | `string`                        | Yes      | The type of token to use for the `Authentication` header; ignored if no `token` option is set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **url**                         | `string`                        | No       | A string giving the URL to connect to.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **username**                    | `string`                        | Yes      | The username for authentication; only used if no username or password is set in the URL and if the `password` option is also used.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **swagger_base_path**           | `string`                        | Yes      | For apps that use swagger schema - sets the base path for swagger endpoints                                                                                                                                                                           



<a id="rest-examples"></a>

#### Example: Simple JSON API

```typescript
rest: {
  url: 'https://api.example.com/v1',
  data: 'json',
}
```

#### Example: OAuth2

```typescript
rest: {
  url: "https://api.secure-example.com",
  data: "json",
  oauth2_client_id: "myclientid",
  oauth2_client_secret: "myclientsecret",
  oauth2_grant_type: 'authorization_code',
  oauth2_auth_url: 'https://api.secure-example.com/oauth/authorize',
  oauth2_token_url: "https://api.secure-example.com/oauth2/token",
  oauth2_scopes: ['default'],
  ping_method: 'GET',
  ping_path: '/api/1.0/users/me',
}
```

#### Example: Using Pre-Obtained Token

```typescript
rest: {
  url: 'https://api.example.com',
  data: 'json',
  token: 'example123',
  token_type: 'Bearer'
}
```

#### Example: Using Basic Auth

```typescript
rest: {
  url: 'https://api.example.com',
  data: 'json',
  username: 'example123',
  password: 'example123'
}
```

### Rest modifiers overview

Sometimes using only REST options is not enough. For instance, you might need to save extra configuration details or dynamically configure options for use in subsequent actions. In these cases, **`rest_modifiers`** come into play.

The **`rest_modifiers`** object allows you to:
- Define additional **connection options** (e.g., `options`).
- List **template options** for dynamic URL substitution (`url_template_options`).
- Configure **post-authentication logic** to adjust connection settings or store tokens (`set_options_post_auth`, `set_options_post_auth_code`).
- Map **connection option names** to **action option names** (`conn_option_map`).
- And more, based on your application's requirements.

> **Note:** examples can be seen [here](#rest-modifiers-examples)

Below is the list of all avialable modifications:



| Field                      | Type                                                                                              | Optional | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|----------------------------|---------------------------------------------------------------------------------------------------|----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **io_timeout_secs**        | `number`                                                                                          | Yes      | Provides the I/O timeout in seconds (**Note**: mentioned in documentation, not yet implemented in the interface).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **options**                | `ModifierOptions`                                                                                 | Yes      | Describes connection options supported by connections for this application; keys are option names, and values are converted to option hashes described by the [ConnectionOptionInfo](https://qoretechnologies.com/manual/qorus/gitlab-docs/develop/qore/modules/ConnectionProvider/html/struct_connection_provider_1_1_connection_option_info.html).                                                                                                                                                                                                                                                                                                                                                                         |
| **required_options**       | `string`                                                                                          | Yes      | A list (according to doc) or a single string (according to code) of required options for connections for this application.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **url_template_options**   | `string[]`                                                                                        | Yes      | A list of option names that will be used to substitute values in URLs; the URL should contain placeholders like `{{option_name}}`.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **set_options_post_auth**  | `(context: Omit<TQoreAppActionFunctionContext<ModifierOptions>, 'opts'>) => Promise<TQoreMappedOptions<ModifierOptions>> \| TQoreMappedOptions<ModifierOptions>` | Yes      | A function that is called *after* authenticating to retrieve additional options to set on the connection. The return value must be an object with serializable values that are connection options; these will be stored on the connection itself. The `context` object has the following keys:<br> &bull; **conn_name** (`string`) -> the connection name, if any<br> &bull; **conn_opts** (`object`) -> connection options + processed options from the auth response + the auth response itself                                                                                                                                                                                                  |
| **set_options_post_auth_code** | `(context: Omit<TQoreAppActionFunctionContext<ModifierOptions>, 'opts'>) => TQoreMappedOptions<ModifierOptions>` | Yes      | A function that is called *after* authenticating to retrieve additional options to set on the connection. The return value must be an object with serializable values that are connection options; **no I/O** should be performed in this function, as it is called from the async connection poller object. Options returned will be stored on the connection itself. The `context` object has the following keys:<br> &bull; **conn_name** (`string`) -> the connection name, if any<br> &bull; **conn_opts** (`object`) -> connection options + processed options from the auth response + the auth response itself                                                                                                                                                |
| **connection_update_option** | `{ option: string; code: (context: TQoreAppActionFunctionContext<ModifierOptions>) => string \| void; }` | Yes      | Allows the REST URL (or related parameters) to be changed when an option value is changed. You define which option triggers the change (`option`), and provide a function (`code`) that returns the new URL (or performs any necessary updates) when that option is updated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **conn_option_map**        | `Record<keyof ModifierOptions, string>`                                                           | Yes      | Maps connection options (normally required options) that map to Swagger path options. The key is the **request** option name, and the value is the **action** option name. The value of the connection option will be used as the value of the given action option in each call where the option is present.                                                                                                                                                                                                                                                                                                                                                                      
<a id="rest-modifiers-examples"></a>
#### Rest modifiers examples

Below is an example demonstrating how to configure **NetSuite** using `rest` options alongside `rest_modifiers`:

```ts
export default {
  // ...
  rest: {
    url: 'https://{{account_id}}.suitetalk.api.netsuite.com/services/rest/record',
    data: 'json',
    oauth2_grant_type: 'authorization_code',
    oauth2_client_id: 'example',
    oauth2_client_secret: 'example',
    oauth2_auth_url: 'https://system.netsuite.com/app/login/oauth2/authorize.nl',
    oauth2_token_url: 'https://{{account_id}}.suitetalk.api.netsuite.com/services/rest/auth/oauth2/v1/token',
    oauth2_alt_url_subst: {
      account_id: 'company=s/_sb([0-9]+)/-sb$1/i', // dynamic substitution logic
    },
    oauth2_scopes: ['rest_webservices'],
    ping_method: 'GET',
    ping_path: 'v1/vendor?limit=1',
  },
  rest_modifiers: {
    // 'options' can define custom connection options specific to your app
    options: {
      account_id: {
        display_name: 'Account ID',
        short_desc: 'The account ID',
        desc: 'The account ID',
        type: 'string',
      }
    },

    // Any option listed in this array is automatically replaced in the 'url' above
    url_template_options: ['account_id'],

    // This function executes *after* authentication to set or adjust connection options
    set_options_post_auth: (context) => {
      if (!context?.conn_opts?.company) {
        throw new Error(`Couldn't set NetSuite account ID: "company" is not set.`);
      }

      // Example of substituting '_SB1234' with '-sb1234'
      const company: string = context.conn_opts.company.replace(/_SB([0-9]+)/, '-sb$1');

      // Return an object containing any connection options to be updated or stored
      return {
        account_id: company,
        oauth2_token_url: `https://${company}.suitetalk.api.netsuite.com/services/rest/auth/oauth2/v1/token`,
      };
    },
  },
};

```

> ##### Key Points
> 1. `rest` object
>     - Defines the base URL (`url`), data serialization type (`data`), OAuth2 parameters, and any additional REST configuration like `ping_method` and `ping_path`.
> 2. `rest_modifiers` object 
>    - `options` (e.g., `account_id`): Allows you to declare or extend custom connection-related options that may be required by your application.
>    - `url_template_options`: List of variable names (e.g., `['account_id']`) that will be automatically substituted in any url fields where `{{account_id}}` appears.
>     - `set_options_post_auth`: A callback function that runs after the authentication flow completes. It can dynamically set or update connection options based on  the authentication response. In the example, it ensures the correct company value is used in both the URL and other relevant connection settings.


<a id="actions-triggers"></a>
### Actions & Triggers

There is just a single field for both `actions` and `triggers`, which takes in an array. 

```typescript
{
  actions: [CustomAction, CustomEventFunctionTrigger, CustomWebhookTrigger]
}
```

To see how to create actions - proceed to [[Actions]], and [[Triggers]] for triggers instructions.

## Next Steps

* [[Actions]]
* [[Triggers]]
* [[Publishing]]