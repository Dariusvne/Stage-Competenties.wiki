## Status

Accepted

## Decision

Implementation of the blob storage will be done communicating with the Azure blob directly from the client using provided diagrams.

## Context

We have to develop a file attachment in the productcard. The project uses Azure, so the decision was made to use Azure Blob for this requirement. There are different ways to implement the Blob storage, next section will go into the options.

# options considered

* **Calling Blob via Server**: 
* **Calling Blob via Client**: