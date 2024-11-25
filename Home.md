**Overview**
The Azure SDK for .NET provides tools and libraries that help developers build .NET applications that integrate seamlessly with Azure services. It simplifies common cloud development tasks, such as storage, messaging, identity management, and resource provisioning, by offering prebuilt functionalities that adhere to the Azure SDK Design Guidelines.

**Getting Started**
To begin, refer to the README.md file available in each library’s project folder under the /sdk directory.
For tutorials, quick starts, and examples, visit [Azure for .NET Developers](https://azure.microsoft.com/en-us/develop/net/).
**Packages Overview**
1. Categories of Packages
Azure SDK libraries are available across the following categories:

Client Libraries - New Releases: Libraries built on Azure.Core with modern features like retries, logging, and identity handling. (E.g., Azure.Storage.Blobs)
Client Libraries - Previous Versions: Older libraries with stable features but limited functionality. (E.g., Microsoft.Azure.KeyVault)
Management Libraries - New Releases: Libraries for provisioning and managing Azure resources (e.g., Azure.ResourceManager.Network).
Management Libraries - Previous Versions: Older management libraries with a broader service range but without modern design enhancements.
2.** How to Identify Packages**
New Client Libraries: Namespaces like Azure.Storage.Blobs.
Previous Client Libraries: Namespaces like Microsoft.Azure.<ServiceName>.
New Management Libraries: Namespaces like Azure.ResourceManager.<Service>.
Previous Management Libraries: Namespaces like Microsoft.Azure.Management.<ServiceName>.
3.** Shared Features in New Client Libraries**
Retry policies for network issues.
Integrated authentication using Azure Identity.
Logging, diagnostics, and error-handling.
Customizable HTTP pipelines.
For detailed features, visit the [Azure.Core Documentation](https://learn.microsoft.com/en-us/dotnet/api/azure.core).

Key Azure SDK Features
1.** Azure Service Bus**
Purpose: A messaging service for enabling asynchronous communication between systems.
Use Cases: Queuing, topic-based publish/subscribe models, and message routing.
Key Features:
Message Sends: Place messages in queues for later processing.
Message Reads: Retrieve and process messages from queues.
2. **Azure Blob Storage**
Purpose: Store unstructured data like files, images, and backups.
Features:
Blob Upload: Save files into storage containers.
Blob List Retrieval: View the contents of a storage container.
Blob Container Deletion: Remove containers and their data.
3.** Azure Key Vault**
Purpose: Securely store and manage secrets, like passwords and API keys.
Features:
Secrets Upload: Add sensitive information to the Key Vault.
Secrets Management: Update, retrieve, or delete secrets.
4.** SAS Token Generation**
Purpose: Generate temporary, secure access tokens for resources like blob storage or queues.
**Features:**
Control access permissions.
Set expiry times for access.
Documentation & Code Samples
Reference Docs: [Azure SDK for .NET API Reference](https://learn.microsoft.com/en-us/dotnet/azure/).
Code Samples: Explore examples for quick starts and advanced use cases.
Contributing to the Repository
How to Contribute
Follow the [Contributing Guide](https://github.com/Azure/azure-sdk-for-net/blob/main/CONTRIBUTING.md).
Ensure you agree to the Contributor License Agreement (CLA).
Reporting Issues
File bugs or feature requests via [GitHub Issues](https://github.com/Azure/azure-sdk-for-net/issues).
Report security issues to [secure@microsoft.com](mailto:secure@microsoft.com).
Community Support
Chat with Developers: Join the conversation at [Gitter Chat](https://gitter.im/azure/azure-sdk-for-net).
Ask Questions: Use [StackOverflow](https://stackoverflow.com/questions/tagged/azure+dotnet) with tags azure and dotnet.
Feature Requests and Design Discussions
Participate in open design discussions and provide feedback on library features.
View open feature requests sorted by popularity on GitHub.
**Programing language:**
c #(C sharp) is used.

