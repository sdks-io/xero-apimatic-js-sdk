
# Getting Started with XERO APIs

## Introduction

The Assets API exposes fixed asset related functions of the Xero Accounting application and can be used for a variety of purposes such as creating assets, retrieving asset valuations etc., The Bank Feeds API is a closed API that is only available to financial institutions that have an established financial services partnership with Xero. If you're an existing financial services partner that wants access, contact your local Partner Manager. If you're a financial institution who wants to provide bank feeds to your business customers, contact us to become a financial services partner., These endpoints are related to managing authentication tokens and identity for Xero API, This is the Xero Projects API

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install xero-apimatic-sdk@1.0.0
```

For additional package details, see the [Npm page for the xero-apimatic-sdk@1.0.0 npm](https://www.npmjs.com/package/xero-apimatic-sdk/v/1.0.0).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `30000` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| oauth2Credentials | [`Oauth2Credentials`](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/auth/oauth-2-authorization-code-grant.md) | The credential object for oauth2 |
| basicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/auth/basic-authentication.md) | The credential object for basicAuth |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import {
  Client,
  Environment,
  LogLevel,
  OauthScopeOauth2,
} from 'xero-apimatic-sdk';

const client = new Client({
  oauth2Credentials: {
    oauthClientId: 'OAuthClientId',
    oauthClientSecret: 'OAuthClientSecret',
    oauthRedirectUri: 'OAuthRedirectUri',
    oauthScopes: [
      OauthScopeOauth2.Email,
      OauthScopeOauth2.Openid
    ]
  },
  basicAuthCredentials: {
    username: 'Username',
    password: 'Password'
  },
  timeout: 30000,
  environment: Environment.Production,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'xero-apimatic-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'xero-apimatic-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** The Xero Accounting API exposes accounting and related functions of the main Xero application and can be used for a variety of purposes such as creating transactions like invoices and credit notes, right through to extracting accounting data via our reports endpoint., Xero API servers, Xero Bank Feeds API base url, Xero Identity service API, Xero API server for projects |

## Authorization

This API uses the following authentication schemes.

* [`OAuth2 (OAuth 2 Authorization Code Grant)`](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/auth/oauth-2-authorization-code-grant.md)
* [`BasicAuth (Basic Authentication)`](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/auth/basic-authentication.md)

## List of APIs

* [Accounting](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/controllers/accounting.md)
* [Asset](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/controllers/asset.md)
* [Bank Feeds](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/controllers/bank-feeds.md)
* [Identity](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/controllers/identity.md)
* [Project](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/controllers/project.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/xero-apimatic-js-sdk/tree/1.0.0/doc/api-error.md)

