# Bank Feeds

```ts
const bankFeedsApi = new BankFeedsApi(client);
```

## Class Name

`BankFeedsApi`

## Methods

* [Get Feed Connections](../../doc/controllers/bank-feeds.md#get-feed-connections)
* [Create Feed Connections](../../doc/controllers/bank-feeds.md#create-feed-connections)
* [Get Feed Connection](../../doc/controllers/bank-feeds.md#get-feed-connection)
* [Delete Feed Connections](../../doc/controllers/bank-feeds.md#delete-feed-connections)
* [Get Statements](../../doc/controllers/bank-feeds.md#get-statements)
* [Create Statements](../../doc/controllers/bank-feeds.md#create-statements)
* [Get Statement](../../doc/controllers/bank-feeds.md#get-statement)


# Get Feed Connections

By passing in the appropriate options, you can search for available feed connections in the system.

```ts
async getFeedConnections(
  xeroTenantId: string,
  page?: number,
  pageSize?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FeedConnections>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `page` | `number \| undefined` | Query, Optional | Page number which specifies the set of records to retrieve. By default the number of the records per set is 10. Example - https://api.xero.com/bankfeeds.xro/1.0/FeedConnections?page=1 to get the second set of the records. When page value is not a number or a negative number, by default, the first set of records is returned. |
| `pageSize` | `number \| undefined` | Query, Optional | Page size which specifies how many records per page will be returned (default 10). Example - https://api.xero.com/bankfeeds.xro/1.0/FeedConnections?pageSize=100 to specify page size of 100. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`bankfeeds`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FeedConnections`](../../doc/models/feed-connections.md).

## Example Usage

```ts
const xeroTenantId = 'Xero-Tenant-Id2';

const page = 1;

const pageSize = 100;

try {
  const response = await bankFeedsApi.getFeedConnections(
    xeroTenantId,
    page,
    pageSize
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

## Example Response *(as JSON)*

```json
{
  "pagination": {
    "page": 1,
    "pageCount": 1,
    "pageSize": 87654321,
    "itemCount": 39
  },
  "items": [
    {
      "id": "c0eb97b5-4f97-465a-8268-276513c14396",
      "accountToken": "foobar31306",
      "accountType": "BANK",
      "accountNumber": "123496842",
      "accountName": "SDK Bank 95921",
      "accountId": "aefbf6be-4285-4ca5-bf39-0f486c8515c7",
      "currency": "GBP",
      "country": "GB"
    },
    {
      "id": "3b44b539-4e39-4d53-9334-d8ba01674752",
      "accountToken": "foobar74770",
      "accountType": "BANK",
      "accountNumber": "123481122",
      "accountName": "SDK Bank 11272",
      "accountId": "fc2f3cc2-126e-40d7-9fc1-12e52d0a71f1",
      "currency": "GBP",
      "country": "GB"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | validation error response | `ApiError` |


# Create Feed Connections

By passing in the FeedConnections array object in the body, you can create one or more new feed connections

```ts
async createFeedConnections(
  xeroTenantId: string,
  body: FeedConnections,
  idempotencyKey?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FeedConnections>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`FeedConnections`](../../doc/models/feed-connections.md) | Body, Required | Feed Connection(s) array object in the body |
| `idempotencyKey` | `string \| undefined` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`bankfeeds`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FeedConnections`](../../doc/models/feed-connections.md).

## Example Usage

```ts
const xeroTenantId = 'Xero-Tenant-Id2';

const body: FeedConnections = {
  items: [
    {
      accountToken: 'foobar71760',
      accountNumber: '123458637',
      accountName: 'SDK Bank 90861',
      accountType: AccountType1.Bank,
      currency: CurrencyCode1.Gbp,
    }
  ],
};

const idempotencyKey = 'KEY_VALUE';

try {
  const response = await bankFeedsApi.createFeedConnections(
    xeroTenantId,
    body,
    idempotencyKey
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof FeedConnectionsError) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
{
  "items": [
    {
      "id": "2a19d46c-2a92-4e50-9401-dcf2cb895be7",
      "accountToken": "foobar71760",
      "status": "PENDING"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | failed to create new feed connection(s)response | [`FeedConnectionsError`](../../doc/models/feed-connections-error.md) |


# Get Feed Connection

By passing in a FeedConnection Id options, you can search for matching feed connections

```ts
async getFeedConnection(
  xeroTenantId: string,
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FeedConnection>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `id` | `string` | Template, Required | Unique identifier for retrieving single object |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`bankfeeds`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FeedConnection`](../../doc/models/feed-connection.md).

## Example Usage

```ts
const xeroTenantId = 'Xero-Tenant-Id2';

const id = '00001770-0000-0000-0000-000000000000';

try {
  const response = await bankFeedsApi.getFeedConnection(
    xeroTenantId,
    id
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

## Example Response *(as JSON)*

```json
{
  "id": "b58b685a-1bee-4904-91f1-fee30bb6ea52",
  "accountToken": "foobar84778",
  "accountType": "BANK",
  "accountNumber": "123434859",
  "accountName": "SDK Bank 5517",
  "accountId": "f4c4d595-da94-493b-999a-19d1ae1f508a",
  "currency": "GBP",
  "country": "GB"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiError` |


# Delete Feed Connections

By passing in FeedConnections array object in the body, you can delete a feed connection.

```ts
async deleteFeedConnections(
  xeroTenantId: string,
  body: FeedConnections,
  idempotencyKey?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<FeedConnections>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`FeedConnections`](../../doc/models/feed-connections.md) | Body, Required | Feed Connections array object in the body |
| `idempotencyKey` | `string \| undefined` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`bankfeeds`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`FeedConnections`](../../doc/models/feed-connections.md).

## Example Usage

```ts
const xeroTenantId = 'Xero-Tenant-Id2';

const body: FeedConnections = {
  items: [
    {
      id: 'b4cc693b-24d9-42ec-a6d4-2943d253ff63',
    }
  ],
};

const idempotencyKey = 'KEY_VALUE';

try {
  const response = await bankFeedsApi.deleteFeedConnections(
    xeroTenantId,
    body,
    idempotencyKey
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

## Example Response *(as JSON)*

```json
{
  "items": [
    {
      "id": "b4cc693b-24d9-42ec-a6d4-2943d253ff63",
      "status": "PENDING"
    },
    {
      "accountToken": "10000125",
      "status": "REJECTED",
      "error": {
        "type": "feed-connected-in-different-organisation",
        "title": "Feed connected in different organisation",
        "detail": "The AccountToken is connected to another Xero Bank Account associated with this bank. This Xero Bank Account belongs to a different Xero Organisation."
      }
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiError` |


# Get Statements

By passing in parameters, you can search for matching statements

```ts
async getStatements(
  xeroTenantId: string,
  page?: number,
  pageSize?: number,
  xeroApplicationId?: string,
  xeroUserId?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Statements>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `page` | `number \| undefined` | Query, Optional | unique id for single object |
| `pageSize` | `number \| undefined` | Query, Optional | Page size which specifies how many records per page will be returned (default 10). Example - https://api.xero.com/bankfeeds.xro/1.0/Statements?pageSize=100 to specify page size of 100. |
| `xeroApplicationId` | `string \| undefined` | Header, Optional | **Default**: `'00000000-0000-0000-0000-0000000010000'` |
| `xeroUserId` | `string \| undefined` | Header, Optional | **Default**: `'00000000-0000-0000-0000-0000030000000'` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`bankfeeds`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Statements`](../../doc/models/statements.md).

## Example Usage

```ts
const xeroTenantId = 'Xero-Tenant-Id2';

const xeroApplicationId = '00000000-0000-0000-0000-0000000010000';

const xeroUserId = '00000000-0000-0000-0000-0000030000000';

try {
  const response = await bankFeedsApi.getStatements(
    xeroTenantId,
    undefined,
    undefined,
    xeroApplicationId,
    xeroUserId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof StatementsError) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
{
  "pagination": {
    "page": 1,
    "pageCount": 210,
    "pageSize": 3,
    "itemCount": 3
  },
  "items": [
    {
      "id": "9817e4b8-82b3-4526-91f7-040bd278053f",
      "feedConnectionId": "6a4b9ff5-3a5f-4321-936b-4796163550f6",
      "status": "REJECTED",
      "startDate": "2019-08-01",
      "endDate": "2019-08-15",
      "startBalance": {
        "amount": 100.0,
        "creditDebitIndicator": "CREDIT"
      },
      "endBalance": {
        "amount": 150.0,
        "creditDebitIndicator": "CREDIT"
      },
      "statementLineCount": 1,
      "errors": [
        {
          "type": "duplicate-statement",
          "title": "Duplicate Statement Received",
          "status": 409,
          "detail": "The received statement was marked as a duplicate."
        }
      ]
    },
    {
      "id": "2fc57bac-7aa7-4981-a5cd-8aee83fe698c",
      "feedConnectionId": "6a4b9ff5-3a5f-4321-936b-4796163550f6",
      "status": "DELIVERED",
      "startDate": "2019-08-01",
      "endDate": "2019-08-15",
      "startBalance": {
        "amount": 100.0,
        "creditDebitIndicator": "CREDIT"
      },
      "endBalance": {
        "amount": 150.0,
        "creditDebitIndicator": "CREDIT"
      },
      "statementLineCount": 1
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | [`StatementsError`](../../doc/models/statements-error.md) |


# Create Statements

```ts
async createStatements(
  xeroTenantId: string,
  body: Statements,
  idempotencyKey?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Statements>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`Statements`](../../doc/models/statements.md) | Body, Required | Statements array of objects in the body |
| `idempotencyKey` | `string \| undefined` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`bankfeeds`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Statements`](../../doc/models/statements.md).

## Example Usage

```ts
const xeroTenantId = 'Xero-Tenant-Id2';

const body: Statements = {
  items: [
    {
      feedConnectionId: '6a4b9ff5-3a5f-4321-936b-4796163550f6',
      startDate: '2019-08-11',
      endDate: '2019-08-11',
      startBalance: {
        amount: 100,
        creditDebitIndicator: CreditDebitIndicator.Credit,
      },
      endBalance: {
        amount: 150,
        creditDebitIndicator: CreditDebitIndicator.Credit,
      },
      statementLines: [
        {
          postedDate: '2019-08-11',
          description: 'My new line',
          amount: 50,
          creditDebitIndicator: CreditDebitIndicator.Credit,
          transactionId: '123446422',
          payeeName: 'StarLord90315',
          reference: 'Foobar95578',
          chequeNumber: '12379009',
          transactionType: 'Refund',
        }
      ],
    },
    {
      feedConnectionId: '2ebe6393-f3bb-48ab-9a0e-b04fa8585a70',
      startDate: '2019-08-11',
      endDate: '2019-08-11',
      startBalance: {
        amount: 100,
        creditDebitIndicator: CreditDebitIndicator.Credit,
      },
      endBalance: {
        amount: 150,
        creditDebitIndicator: CreditDebitIndicator.Credit,
      },
      statementLines: [
        {
          postedDate: '2019-08-11',
          description: 'My new line',
          amount: 50,
          creditDebitIndicator: CreditDebitIndicator.Credit,
          transactionId: '123449402',
          payeeName: 'StarLord56705',
          reference: 'Foobar67355',
          chequeNumber: '12379350',
          transactionType: 'Currency Conversion Fee',
        }
      ],
    }
  ],
};

const idempotencyKey = 'KEY_VALUE';

try {
  const response = await bankFeedsApi.createStatements(
    xeroTenantId,
    body,
    idempotencyKey
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof StatementsError) {
      console.log(error.result);
    } else if (error instanceof ErrorError1Error) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
{
  "items": [
    {
      "id": "d69b02b7-a30c-464a-99cf-ba9770373c61",
      "feedConnectionId": "6a4b9ff5-3a5f-4321-936b-4796163550f6",
      "status": "PENDING"
    },
    {
      "id": "598f255c-015b-4138-93df-2e06c64565b3",
      "feedConnectionId": "2ebe6393-f3bb-48ab-9a0e-b04fa8585a70",
      "status": "PENDING"
    }
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Statement failed validation | [`StatementsError`](../../doc/models/statements-error.md) |
| 403 | Invalid application or feed connection | [`ErrorError1Error`](../../doc/models/error-error-1-error.md) |
| 409 | Duplicate statement received | [`StatementsError`](../../doc/models/statements-error.md) |
| 413 | Statement exceeds size limit | [`StatementsError`](../../doc/models/statements-error.md) |
| 422 | Unprocessable Entity | [`StatementsError`](../../doc/models/statements-error.md) |
| 500 | Intermittent Xero Error | [`StatementsError`](../../doc/models/statements-error.md) |


# Get Statement

By passing in a statement id, you can search for matching statements

```ts
async getStatement(
  xeroTenantId: string,
  statementId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Statement>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `statementId` | `string` | Template, Required | statement id for single object |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`bankfeeds`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Statement`](../../doc/models/statement.md).

## Example Usage

```ts
const xeroTenantId = 'Xero-Tenant-Id2';

const statementId = '00001fb4-0000-0000-0000-000000000000';

try {
  const response = await bankFeedsApi.getStatement(
    xeroTenantId,
    statementId
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

## Example Response *(as JSON)*

```json
{
  "id": "97aca24a-dd10-4cda-98c7-1084a048257b",
  "feedConnectionId": "6a4b9ff5-3a5f-4321-936b-4796163550f6",
  "status": "DELIVERED",
  "startDate": "2019-08-11",
  "endDate": "2019-10-11",
  "startBalance": {
    "amount": 100.0,
    "creditDebitIndicator": "CREDIT"
  },
  "endBalance": {
    "amount": 150.0,
    "creditDebitIndicator": "CREDIT"
  },
  "statementLineCount": 1
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Statement not found | `ApiError` |

