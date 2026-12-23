# GetBookingProposalBookingType

Type of the booking proposal. Required for Business Central, where only BILL, INVOICE, BILL_CREDIT_NOTE and INVOICE_CREDIT_NOTE are supported

## Example Usage

```typescript
import { GetBookingProposalBookingType } from "@maesn/typescript-sdk/models/operations";

let value: GetBookingProposalBookingType = "CREDIT_CARD";
```

## Values

```typescript
"INVOICE" | "BILL" | "CREDIT_NOTE" | "CREDIT_CARD" | "EXPENSE" | "INVOICE_CREDIT_NOTE" | "BILL_CREDIT_NOTE" | "DOWN_PAYMENT" | "OTHER"
```