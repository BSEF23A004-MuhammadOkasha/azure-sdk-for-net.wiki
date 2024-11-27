**Overview**
The Azure SDK for .NET is a set of tools and libraries that make it easy for developers to build .NET applications that work with Azure services. It simplifies common tasks like managing storage, sending messages, handling identities, and provisioning resources. The SDK follows the Azure SDK Design Guidelines to ensure consistency and usability.

**Getting Started**
Read the Docs: Check the README.md file in each library’s project folder under /sdk.
Tutorials and Examples: Visit the Azure for .NET Developers page for quick starts and examples.
Categories of Azure SDK Libraries
Client Libraries - New Releases

Designed with modern features like retries, logging, and Azure Identity support.
**Example:** Azure.Storage.Blobs.
Client Libraries - Previous Versions

Older libraries with fewer features but still reliable.
Example: Microsoft.Azure.KeyVault.
Management Libraries - New Releases

Helps manage and provision Azure resources with modern design principles.
Example: Azure.ResourceManager.Network.
Management Libraries - Previous Versions

Covers more Azure services but lacks modern enhancements.
Example: Microsoft.Azure.Management.*.
****How to Identify Packages****
New Client Libraries: Start with Azure.* (e.g., Azure.Storage.Blobs).
Previous Client Libraries: Start with Microsoft.Azure.*.
New Management Libraries: Start with Azure.ResourceManager.*.
Previous Management Libraries: Start with Microsoft.Azure.Management.*.
Shared Features in New Client Libraries
Retry Policies: Automatically handles network issues.
Azure Identity Integration: Simplifies authentication.
Logging and Diagnostics: Provides detailed error and performance insights.
Custom HTTP Pipelines: Allows advanced configuration for API requests.
Learn more in the Azure.Core Documentation.

**Key Azure SDK Features**
1. Azure Service Bus
Purpose: A messaging service for communication between systems.
Features:
Message Sending: Add messages to queues for later use.
Message Reading: Process messages from queues.
2. Azure Blob Storage
Purpose: Store unstructured data like files, images, and backups.
Features:
Blob Upload: Save files in storage.
Blob List Retrieval: View files in a container.
Blob Container Deletion: Remove containers and their data.
3. Azure Key Vault
Purpose: Safely store secrets like passwords and API keys.
Features:
Secrets Upload: Add sensitive information.
Secrets Management: Update, retrieve, or delete secrets.
4. SAS Token Generation
Purpose: Create temporary secure access to resources like blobs or queues.
Features:
Control access permissions.
Set expiry times for tokens.
Documentation and Code Samples
API Reference: Visit the Azure SDK for .NET API Reference for detailed documentation.
Code Samples: Explore examples to get started quickly or build advanced solutions.
Contributing to the Repository
**How to Contribute:**

Follow the steps in the Contributing Guide.
Sign the Contributor License Agreement (CLA).
Reporting Issues:

File bugs or requests on GitHub.
Report security issues to secure@microsoft.com.
**Community Support**
Chat with Developers: Join the conversation on Gitter Chat.
Ask Questions: Use StackOverflow with tags like azure and dotnet.
Feature Requests: Suggest or vote on features on GitHub.
**Programming Language**
The Azure SDK for .NET is built using C#.






