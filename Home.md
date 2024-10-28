# Wiki for `pagopa-fdr`!

### Create Flow by PSP

```mermaid
sequenceDiagram
    autonumber
    PSP->>FDR3: POST /flows (Create Flow)
    FDR3-->FDR3: validate the flow (with apiconfig cache)
    FDR3->>Mongo: find in fdr_insert (409 if already exists)
    FDR3->>Mongo: find in fdr_publish (get revision number)
    FDR3->>Blob Storage RE: save the flow Blob Storage RE
    FDR3->>Event Hub RE: save the flow EH RE

```

### Add payments to a flow

```mermaid
sequenceDiagram
    autonumber
    PSP->>FDR3: PUT /payment-add (Add payment to flow)
    FDR3-->FDR3: validate the list of payments (with apiconfig cache)
    FDR3->>Mongo: find in fdr_insert (404 not found if the flow doesn't exist)
    FDR3->>Mongo: find in fdr_payment_insert (find duplicates)
    FDR3-->FDR3: validate the indexes
    FDR3->>Mongo: save the list of payments in fdr_payment_insert      
```

