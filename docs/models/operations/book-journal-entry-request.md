# BookJournalEntryRequest

## Example Usage

```typescript
import { BookJournalEntryRequest } from "@maesn/typescript-sdk/models/operations";

let value: BookJournalEntryRequest = {
  journalEntryId: "<id>",
  body: {},
};
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `journalEntryId`                                                                    | *string*                                                                            | :heavy_check_mark:                                                                  | N/A                                                                                 |
| `companyId`                                                                         | *string*                                                                            | :heavy_minus_sign:                                                                  | ID of the company (required for multi-company target systems)                       |
| `apiKey`                                                                            | *string*                                                                            | :heavy_minus_sign:                                                                  | API key                                                                             |
| `accountKey`                                                                        | *string*                                                                            | :heavy_minus_sign:                                                                  | Account key                                                                         |
| `body`                                                                              | [models.BookJournalEntryRequestDto](../../models/book-journal-entry-request-dto.md) | :heavy_check_mark:                                                                  | N/A                                                                                 |