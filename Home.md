Welcome to the pagopa-fdr wiki!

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
