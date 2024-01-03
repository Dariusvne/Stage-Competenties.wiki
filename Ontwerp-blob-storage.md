## Status

Accepted

## Decision

Implementation of the blob storage will be done communicating with the Azure blob directly from the client using provided diagrams.

## Context

We have to develop a file attachment in the productcard. The project uses Azure, so the decision was made to use Azure Blob for this requirement. There are different ways to implement the Blob storage, next section will go into the options.

# Options considered

* **Server implementation**: This option makes use of the server to send an attachment to the Blob storage. An advantage of this, is the ability to apply input validation to incoming files. however, this implementation would be a bit slower, since the file has to go to the server first before it is send to the blob storage.

* **Client implementation**: In this case the client communicates with the Blob Directly. This is fast, since the server is not included in the communication. It also means that larger files are allowed, because we wont have to temporarly save them on the server. A downside is the lack of input validation, we have to rely on Azure to be able to verify the attachment. 

# Reason for decision

 1. **Performance**: The speed is very important, so to gain the maximum amount of performance we decided to not include the server
 2. **Security**: Making sure the files do not contain malious scripts is not one of our concerns. We will never download the attachments of the users.
 3. **Validation**: Input validation can be done when the files arrive in the Azure Blob.

## Implementation

Within this chapter the design will be shown using a class diagram and a sequence diagram. The class diagram shows the design for the implementation in the client. The sequence diagram will display the interaction between the Client, Server and Blob storage.

## Class diagram

The code is structured uing the MVVM principles (see: [MVVM](https://github.com/Brink-Software/Ibis.MKI/wiki/%5BADR-007%5D-MVVM-Design-Pattern-in-the-ProductCard-Epic)). This can be seen in the class diagram below:

![Class Diagram](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/4d1418ec-a410-43f3-bb86-2683d9ddeed3)

_Image 1: Class diagram_

## Context diagram
![image](https://github.com/Dariusvne/Competentie_Analyseren/assets/101554282/02f8e917-bb99-40e5-b5a4-7fd322d9ef81)

_Image 2: Sequence diagram_

