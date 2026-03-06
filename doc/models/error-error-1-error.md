
# Error Error 1 Error

On error, the API consumer will receive an HTTP response with a HTTP Status Code of 4xx or 5xx and a Content-Type of application/problem+json.

*This model accepts additional fields of type unknown.*

## Structure

`ErrorError1Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `string \| undefined` | Optional | Human readable high level error description. |
| `status` | `number \| undefined` | Optional | The numeric HTTP Status Code, e.g. 404 |
| `detail` | `string \| undefined` | Optional | Human readable detailed error description. |
| `type` | [`Type11 \| undefined`](../../doc/models/type-11.md) | Optional | Identifies the type of error. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "title": "Invalid Application",
  "status": 403,
  "detail": "The application has not been configured to use these API endpoints.",
  "type": "invalid-application",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

