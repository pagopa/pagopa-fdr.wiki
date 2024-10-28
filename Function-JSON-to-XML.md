Definition of the function [QueueFdrJsonToXmlEventProcessor](https://github.com/pagopa/pagopa-fdr-json-to-xml/blob/847050b0f97e69304506650c7243fa03b8aa9c3d/src/main/java/it/gov/pagopa/fdrjsontoxml/FdrJsonToXml.java)

## Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    Conversion Queue->>Function: new flow trigger
    Function->>FDR1: call fdr1 with xml request
```