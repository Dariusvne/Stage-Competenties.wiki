## Status

In-progress 

## Decision

The decision to implement blob storage involves direct communication with Azure Blob Storage from the client, as depicted in the provided diagrams. This resolution emerged during a refinement session dedicated to discussing this particular aspect. Originating from the insights of Wema Wuyts (Software Architect) the team collectively opted for a client-side implementation.

## Context

The development task entails the integration of file attachments into product cards within the project. Users express the need for an attachment feature to provide supporting evidence or additional information for a product card, emphasizing that the credibility of product cards is significantly enhanced with this functionality.

The specified acceptance criteria for this feature are as follows:

1. Ability to add one or multiple files to the product card form.
2. Overview of added files on a product card form.
3. Overwriting a file with the same name and extension.
4. Maximum of 10 attachments per product card.
5. All file types are allowed.
6. Maximum file size of 2 GB.
7. Loading bar for smoother handling of large file uploads.
8. User support during the uploading process.
9. All displays of the product card form remain intact.
10. Nice to have: Ability to continue working on the product card during file uploads.

After careful consideration, Azure Blob Storage has been selected as the preferred solution for meeting these requirements. The subsequent section outlines the various implementation options that were explored in the decision-making process.

# Options considered

* **Server implementation**: This approach involves using the server as an intermediary to send attachments to Azure Blob Storage. It offers the advantage of implementing input validation for incoming files. However, it introduces some latency as files must first traverse the server before reaching the blob storage. This would not be a problem if the acceptance criteria did not contain the requirement for larger files, but when a user uploads such a big file it is bound to get slow.

* **Client implementation**: In this scenario, the client directly communicates with Azure Blob Storage. This method prioritizes speed, as the server is bypassed in the communication process. Additionally, it allows for the handling of larger files without the need for temporary storage on the server. One drawback is the absence of direct input validation via the server, relying on Azure's capabilities to verify attachments. The implementation is inspired by this [Microsoft Documentation](https://learn.microsoft.com/en-us/azure/architecture/patterns/valet-key). 

# Reason for decision

 1. **Performance**: Emphasizing speed is crucial, and opting for a direct client-to-blob approach maximizes performance by excluding the server from the communication flow.  However, it is important to note that the allowance of 2 GB-sized files introduces a potential challenge. Downloading such large files directly on the server could lead to significant delays and inefficiencies due to the substantial data volume involved.
 2. **Security**: The worry about malicious scripts in files is avoided by not having the system download any user attachments. The crucial aspect is ensuring that the SAS token request is routed through the server, as it prevents unauthorized access to any file, including those from other companies. This precaution is a must to protect the users and their data.  
 3. **Validation**: Input validation can be effectively carried out in the client and as files arrive in Azure Blob Storage. This way we ensure that all the acceptance criteria are met. 

## Implementation

This section outlines the design through a class diagram and a sequence diagram. The class diagram illustrates the structure of the client implementation, aligning with the code's unit structure. The sequence diagram illustrates the interaction among the Client, Server, and Azure Blob Storage.

### Class diagram

The code follows the same structure as the units within the productcard in the system:

![Class Diagram](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/4d1418ec-a410-43f3-bb86-2683d9ddeed3)

_Image 1: Class diagram_

### Context diagram

This context diagram provides an overview of the flow and interactions among different components in the design:

1. The Client gets the SAS token from the server
2. The Server requests the SAS token from Azure
3. Now that the Client has the SAS token it is able to send HTTP request to the blob directly.

We chose to request the SAS token through the server to manage blob access effectively. This ensures that only the server has the authorization to request data from the blob. If the client were responsible for this process, it would lack the necessary authorization, leading to potential security issues. Centralizing this authorization on the server helps identify and control who requests the SAS, preventing unauthorized access to the data.

![image](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/02f8e917-bb99-40e5-b5a4-7fd322d9ef81)

_Image 2: Sequence diagram_

### Blob structure

The organization of Blob storage will involve the creation of directories that correspond to the unique identifiers of product cards. Within each directory, images associated with a specific product card will be stored. This hierarchical structure ensures a systematic arrangement, enabling efficient retrieval of files associated with their respective product cards.

Example:

  * 1635dd2b-208b-4861-85b1-7b62e7f7d127 (this is a productcard ID)
     - image1.png
     - image2.png
     - test.csv
  * 6a3cae00-e80d-4651-bda4-5440bc53609b
     - example.pdf
     - image3.pdf


## Implications

* When coming across unpredicted problems this document should be updated accordingly.
* Requesting the SAS token needs to be done correctly, implementing this the wrong would mean a huge exposure of user data.
* Backups should be made regularly, this way the user data is not lost when experiencing a major bug.

