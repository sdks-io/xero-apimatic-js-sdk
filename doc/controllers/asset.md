# Asset

```ts
const assetApi = new AssetApi(client);
```

## Class Name

`AssetApi`

## Methods

* [Get Assets](../../doc/controllers/asset.md#get-assets)
* [Create Asset](../../doc/controllers/asset.md#create-asset)
* [Get Asset by Id](../../doc/controllers/asset.md#get-asset-by-id)
* [Get Asset Types](../../doc/controllers/asset.md#get-asset-types)
* [Create Asset Type](../../doc/controllers/asset.md#create-asset-type)
* [Get Asset Settings](../../doc/controllers/asset.md#get-asset-settings)


# Get Assets

By passing in the appropriate options, you can search for available fixed asset in the system

```ts
async getAssets(
  xeroTenantId: string,
  status: AssetStatusQueryParam,
  page?: number,
  pageSize?: number,
  orderBy?: OrderBy,
  sortDirection?: SortDirection,
  filterBy?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Assets>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `status` | [`AssetStatusQueryParam`](../../doc/models/asset-status-query-param.md) | Query, Required | Required when retrieving a collection of assets. See Asset Status Codes |
| `page` | `number \| undefined` | Query, Optional | Results are paged. This specifies which page of the results to return. The default page is 1. |
| `pageSize` | `number \| undefined` | Query, Optional | The number of records returned per page. By default the number of records returned is 10. |
| `orderBy` | [`OrderBy \| undefined`](../../doc/models/order-by.md) | Query, Optional | Requests can be ordered by AssetType, AssetName, AssetNumber, PurchaseDate and PurchasePrice. If the asset status is DISPOSED it also allows DisposalDate and DisposalPrice. |
| `sortDirection` | [`SortDirection \| undefined`](../../doc/models/sort-direction.md) | Query, Optional | ASC or DESC |
| `filterBy` | `string \| undefined` | Query, Optional | A string that can be used to filter the list to only return assets containing the text. Checks it against the AssetName, AssetNumber, Description and AssetTypeName fields. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Assets`](../../doc/models/assets.md).

## Example Usage

```ts
const xeroTenantId = 'YOUR_XERO_TENANT_ID';

const status = AssetStatusQueryParam.Draft;

const page = 1;

const pageSize = 5;

const orderBy = OrderBy.AssetName;

const filterBy = 'Company Car';

try {
  const response = await assetApi.getAssets(
    xeroTenantId,
    status,
    page,
    pageSize,
    orderBy,
    undefined,
    filterBy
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiError` |


# Create Asset

Adds an asset to the system

```ts
async createAsset(
  xeroTenantId: string,
  body: Asset,
  idempotencyKey?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Asset>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`Asset`](../../doc/models/asset.md) | Body, Required | Fixed asset you are creating |
| `idempotencyKey` | `string \| undefined` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`assets`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Asset`](../../doc/models/asset.md).

## Example Usage

```ts
const xeroTenantId = 'YOUR_XERO_TENANT_ID';

const body: Asset = {
  assetName: 'Computer74863',
  assetNumber: '123477544',
  purchaseDate: '2020-01-01',
  purchasePrice: 100,
  disposalPrice: 23.23,
  assetStatus: AssetStatus.Draft,
  bookDepreciationSetting: {
    depreciationMethod: DepreciationMethod.StraightLine,
    averagingMethod: AveragingMethod.ActualDays,
    depreciationRate: 0.5,
    depreciationCalculationMethod: DepreciationCalculationMethod.None,
  },
  bookDepreciationDetail: {
    currentCapitalGain: 5.32,
    currentGainLoss: 3.88,
    depreciationStartDate: '2020-01-02',
    costLimit: 100,
    currentAccumDepreciationAmount: 2.25,
  },
  additionalProperties: {
    'AccountingBookValue': 99.5
  },
};

const idempotencyKey = 'KEY_VALUE';

try {
  const response = await assetApi.createAsset(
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
    if (error instanceof Assets400Error) {
      console.log(error.result);
    }
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | invalid input, object invalid | [`Assets400Error`](../../doc/models/assets-400-error.md) |


# Get Asset by Id

By passing in the appropriate asset id, you can search for
a specific fixed asset in the system

```ts
async getAssetById(
  xeroTenantId: string,
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Asset>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `id` | `string` | Template, Required | fixed asset id for single object |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Asset`](../../doc/models/asset.md).

## Example Usage

```ts
const xeroTenantId = 'YOUR_XERO_TENANT_ID';

const id = '00000000-0000-0000-0000-000000000000';

try {
  const response = await assetApi.getAssetById(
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiError` |


# Get Asset Types

By passing in the appropriate options, you can search for available fixed asset types in the system

```ts
async getAssetTypes(
  xeroTenantId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetType[]>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetType[]`](../../doc/models/asset-type.md).

## Example Usage

```ts
const xeroTenantId = 'YOUR_XERO_TENANT_ID';

try {
  const response = await assetApi.getAssetTypes(xeroTenantId);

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
[
  {
    "assetTypeId": "710255c6-d2ed-4463-b992-06c8685add5e",
    "assetTypeName": "Computer Equipment",
    "fixedAssetAccountId": "37c35de7-8df0-44bf-8e7c-f1f67cf6a278",
    "depreciationExpenseAccountId": "0fbd1820-9dd0-454a-9515-6ec076a84cf7",
    "accumulatedDepreciationAccountId": "512eac06-6894-47cd-b421-673b4ca2693a",
    "bookDepreciationSetting": {
      "depreciableObjectId": "710255c6-d2ed-4463-b992-06c8685add5e",
      "depreciableObjectType": "AssetType",
      "bookEffectiveDateOfChangeId": "39b9c2e9-62b1-4efc-ab75-fa9152ffaa5f",
      "depreciationMethod": "StraightLine",
      "averagingMethod": "FullMonth",
      "depreciationRate": 25.0,
      "depreciationCalculationMethod": "None"
    },
    "taxDepreciationSettings": [],
    "locks": 0,
    "lockPrivateUseAccount": false
  },
  {
    "assetTypeId": "1a398a67-9d9d-4783-8689-14a8efce89d9",
    "assetTypeName": "Machinery97704",
    "fixedAssetAccountId": "5c93f577-c48f-44cd-8593-01489e319c2b",
    "depreciationExpenseAccountId": "adc14376-c960-43f0-b7f3-4063e5098039",
    "accumulatedDepreciationAccountId": "9195cadd-8645-41e6-9f67-7bcd421defe8",
    "bookDepreciationSetting": {
      "depreciableObjectId": "1a398a67-9d9d-4783-8689-14a8efce89d9",
      "depreciableObjectType": "AssetType",
      "bookEffectiveDateOfChangeId": "6d09a96d-7768-4f28-95e8-c9ac870fe36e",
      "depreciationMethod": "DiminishingValue100",
      "averagingMethod": "ActualDays",
      "depreciationRate": 40.0,
      "depreciationCalculationMethod": "None"
    },
    "taxDepreciationSettings": [],
    "locks": 0,
    "lockPrivateUseAccount": false
  }
]
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiError` |


# Create Asset Type

Adds an fixed asset type to the system

```ts
async createAssetType(
  xeroTenantId: string,
  body: AssetType,
  idempotencyKey?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AssetType>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `body` | [`AssetType`](../../doc/models/asset-type.md) | Body, Required | Asset type to add |
| `idempotencyKey` | `string \| undefined` | Header, Optional | This allows you to safely retry requests without the risk of duplicate processing. 128 character max. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`assets`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AssetType`](../../doc/models/asset-type.md).

## Example Usage

```ts
const xeroTenantId = 'YOUR_XERO_TENANT_ID';

const body: AssetType = {
  assetTypeName: 'Machinery11004',
  bookDepreciationSetting: {
    depreciationMethod: DepreciationMethod.DiminishingValue100,
    averagingMethod: AveragingMethod.ActualDays,
    depreciationRate: 0.05,
    depreciationCalculationMethod: DepreciationCalculationMethod.None,
  },
  fixedAssetAccountId: '3d8d063a-c148-4bb8-8b3c-a5e2ad3b1e82',
  depreciationExpenseAccountId: 'd1602f69-f900-4616-8d34-90af393fa368',
  accumulatedDepreciationAccountId: '9195cadd-8645-41e6-9f67-7bcd421defe8',
};

const idempotencyKey = 'KEY_VALUE';

try {
  const response = await assetApi.createAssetType(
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
    if (error instanceof AssetTypes400Error) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
{
  "assetTypeId": "85509b5d-308e-420d-9532-b85105058916",
  "assetTypeName": "Machinery11004",
  "fixedAssetAccountId": "3d8d063a-c148-4bb8-8b3c-a5e2ad3b1e82",
  "depreciationExpenseAccountId": "d1602f69-f900-4616-8d34-90af393fa368",
  "accumulatedDepreciationAccountId": "9195cadd-8645-41e6-9f67-7bcd421defe8",
  "bookDepreciationSetting": {
    "depreciableObjectId": "00000000-0000-0000-0000-000000000000",
    "depreciableObjectType": "None",
    "depreciationMethod": "DiminishingValue100",
    "averagingMethod": "ActualDays",
    "depreciationRate": 0.05,
    "depreciationCalculationMethod": "None"
  },
  "locks": 0,
  "lockPrivateUseAccount": false
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | invalid input, object invalid | [`AssetTypes400Error`](../../doc/models/asset-types-400-error.md) |
| 409 | a type already exists | `ApiError` |


# Get Asset Settings

By passing in the appropriate options, you can search for available fixed asset types in the system

```ts
async getAssetSettings(
  xeroTenantId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Setting>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xeroTenantId` | `string` | Header, Required | Xero identifier for Tenant |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### OAuth2

`assets`, `assets.read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Setting`](../../doc/models/setting.md).

## Example Usage

```ts
const xeroTenantId = 'YOUR_XERO_TENANT_ID';

try {
  const response = await assetApi.getAssetSettings(xeroTenantId);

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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | bad input parameter | `ApiError` |

