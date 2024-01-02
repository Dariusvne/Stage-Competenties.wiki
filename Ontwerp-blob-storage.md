## Status

Accepted

## Decision

Implementation of the blob storage will be done communicating with the Azure blob directly from the client using provided diagrams.

## Context

We have to develop a file attachment in the productcard. The project uses Azure, so the decision was made to use Azure Blob for this requirement. There are different ways to implement the Blob storage, next section will go into the options.

# options considered

* **Server implementation**: This option makes use of the server to send an attachment to the Blob storage. An advantage of this, is the ability to apply input validation to incoming files. however, this implementation would be a bit slower, since the file has to go to the server first before it is send to the blob storage.
* **Client implementation**: