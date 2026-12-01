# GuestLinkRenewResponse

Response body of a successful guest link renewal. `withPin` is true exactly when the renewal email contains a PIN, which is the case when a valid guest session authorized the renewal. It is false otherwise, which also covers the case where nothing was sent because the newest link can still be redeemed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**withPin** | **boolean** | Whether the renewal email contains a PIN. | [default to undefined]

## Example

```typescript
import { GuestLinkRenewResponse } from './api';

const instance: GuestLinkRenewResponse = {
    withPin,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
