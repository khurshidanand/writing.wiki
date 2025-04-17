# Using Public API to Manage IP Addresses
Developer Portal allows you to update, add, and delete IP addresses in bulk according to your requirements using the public API calls. This option enables all types of users to manage the IP addresses that suit the security requirements of their network environment.

## Advantages of Using Public API Calls
Following are the advantages of using public API calls:
* **Flexible IP Address List Customization**: Users have higher flexibility to customize the IP address lists according to their requirements. For example, small organizations can deploy lean IP address lists, while large organizations can deploy huge IP address lists.
* **Security Compliance**: Ensures that only correctly formatted IP addresses are in the IP address lists and there are no duplicate IP addresses. For example, all IP addresses must be between /13 and /32 subnet masks. IP addresses above /24 are automatically changed to /24 subnets.
* **Enhanced Efficiency**: All types of users can perform bulk actions using the API calls. Users can add, update, and delete IP addresses based on the traffic in their networks.
* **Third-party Support**: Facilitates third-party SIEM (Security Information and Event Management) integrations and streamlines the management of IP address lists.

## Accessing Developer Portal
To access Developer Portal, perform these steps:
1. Expand the user profile icon, available at the top right-hand side. 
1. Click **Developer Portal**. 
The API Suite page is displayed. Here all the API calls are available, using which you can add, update, or delete the IP addresses. 
However, before you send API calls, it is mandatory to generate an Auth Token first, for which you must have Client Key and Client Secret with you. 
To know how to generate **Client Key** and **Client Secret**, see [Adding Service Accounts](https://github.com/khurshidanand/writing/wiki/Adding-Service-Accounts).
1. Expand the **/api/external-api/token/tenant/{tenantName}** API call under **external-api-controller** to generate an **Auth Token**. 
1. Click the **Try it out** button.
1. Enter the **Tenant Name** in the tenantName field.
1. Enter **Client ID** and **Client Secret** in the Request Body. 
Figure 1 : Generating Auth Token

 
1. Click **Execute** to generate an **Auth Token**. The Auth Token is displayed under the Response section. You must use this Auth Token to send subsequent API calls.