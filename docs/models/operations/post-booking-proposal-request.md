# PostBookingProposalRequest

## Example Usage

```typescript
import { PostBookingProposalRequest } from "@maesn/typescript-sdk/models/operations";

let value: PostBookingProposalRequest = {
  bookingProposalId: "<id>",
};
```

## Fields

| Field                                                                                                      | Type                                                                                                       | Required                                                                                                   | Description                                                                                                |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `bookingProposalId`                                                                                        | *string*                                                                                                   | :heavy_check_mark:                                                                                         | N/A                                                                                                        |
| `bookingType`                                                                                              | [operations.PostBookingProposalBookingType](../../models/operations/post-booking-proposal-booking-type.md) | :heavy_minus_sign:                                                                                         | Booking type of the booking proposal                                                                       |
| `companyId`                                                                                                | *string*                                                                                                   | :heavy_minus_sign:                                                                                         | ID of the company (required for multi-company target systems)                                              |
| `environmentName`                                                                                          | *string*                                                                                                   | :heavy_minus_sign:                                                                                         | Environment name (required for multi-environment systems such as Business Central)                         |
| `apiKey`                                                                                                   | *string*                                                                                                   | :heavy_minus_sign:                                                                                         | API key                                                                                                    |
| `accountKey`                                                                                               | *string*                                                                                                   | :heavy_minus_sign:                                                                                         | Account key                                                                                                |