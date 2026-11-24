---

copyright:
  years: 2026
lastupdated: "2026-11-24"

keywords: ai, inference, authentication, service ID, API key

subcollection: inference

---

{{site.data.keyword.attribute-definition-list}}


# Creating a service ID and API key for {{site.data.keyword.instructlab_short}}
{: #inf-create-api-key}

API keys authenticate requests to the {{site.data.keyword.instructlab_short}} API. Using a service ID API key is recommended to manage and delegate access permissions.
{: shortdesc}

To learn more about service IDs and service ID API keys, see [Creating and working with service IDs](/docs/iam?topic=iam-serviceids) and [Managing service ID API keys](/docs/iam?topic=iam-serviceidapikeys).

You can also authenticate with a user API key. For more information, see [Managing user API keys](/docs/iam?topic=iam-userapikey).

When you create the service ID, assign the Writer service access role to create chat completions. Assign the Reader service access role if you need only to view model information or read chat completions. Platform access roles are not required for API access.
{: tip}

## Before you begin
{: #inf-create-api-key-prereqs}

* Create a Pay-As-You-Go or Subscription {{site.data.keyword.cloud_notm}} account. Trial accounts are not supported. For more information or to upgrade your account, see [Account types](/docs/account?topic=account-accounts-types).

* Create [a {{site.data.keyword.instructlab_short}} project](/docs/inference?topic=inference-project).

* Download and install the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-getting-started).{: cli}

## Creating a service ID and API key from your project
{: #inf-create-api-key-project-ui}
{: ui}

A service ID manages access for applications and automated workflows. When you create a service ID directly within your project, the Writer service access role is automatically assigned so that you can create chat completions.

1. Go to the [{{site.data.keyword.instructlab_short}} projects](https://cloud.ibm.com/inference/projects){: external} page, and select your project.
1. In the **Using the API** section, click **Create API key**.
1. Click **Next**, and select **This project only** to restrict access to the current project.
1. Click **Create**.
1. Copy the API key and store it securely. The API key value cannot be displayed again.

## Creating a service ID and API key in Identity and Access Management (IAM)
{: #inf-create-api-key-iam}
{: ui}

Alternatively, you can create the service ID and API key in the {{site.data.keyword.cloud_notm}} console by using IAM.

### Creating a service ID and assigning access in IAM
{: #inf-create-api-key-sid-iam}

Create the service ID, then assign it access to your project.

1. In the {{site.data.keyword.cloud_notm}} console, go to **Manage** > **Access (IAM)** > **[Service IDs](/iam/serviceids){: external}** and click **Create**.

1. Enter a name and description for your service ID, then click **Create**.

1. From the service ID page, click **Assign access**.

1. Select **{{site.data.keyword.instructlab_short}}** as the service.

1. Within **Resources**, select **Specific resources** and choose your project.

1. Within **Roles and actions**, select **Writer** as the service access role.

1. Review the access summary and click **Assign**.

### Creating a service ID API key in IAM
{: #inf-create-api-key-key-iam}

Now that your service ID has access to your project, create a service ID API key.

1. From the service ID page, click **API keys**.

1. Click **Create** and enter a name for your API key.

1. For leaked key handling, select **Disable the leaked key** to automatically disable the key if it's detected as leaked.

1. Set an expiration date for the key. Regular key rotation is recommended for security.

1. Click **Create**.

1. Copy the API key and save it in a secure location. The key cannot be viewed again.

## Creating a service ID and API key by using the CLI
{: #inf-create-api-key-cli-steps}
{: cli}

1. Create a service ID:

   ```sh
   ibmcloud iam service-id-create sample-sid
   ```
   {: pre}

1. To assign the policy to a specific {{site.data.keyword.short_name}} project, you need the project's service instance ID. To get the ID, run the following command, where `<service_instance_name>` is the name of your {{site.data.keyword.short_name}} project:

   ```sh
   ibmcloud resource service-instance <service_instance_name> --id
   ```
   {: pre}

   To list your service instances and their names, run the following command:

   ```sh
   ibmcloud resource service-instances --service-name instructlab
   ```
   {: pre}

1. Assign an access policy to the service ID.

   Example command to assign the Writer service access role to the service ID `sample-sid` for a specific {{site.data.keyword.short_name}} project in the account. Replace `<service_instance_id>` with the ID from the previous command:

   ```sh
   ibmcloud iam service-policy-create sample-sid --roles Writer --service-name instructlab --attributes "serviceInstance=<service_instance_id>"
   ```
   {: pre}

   Example command to assign the Writer service access role to the service ID `sample-sid` for all {{site.data.keyword.short_name}} projects in the account:

   ```sh
   ibmcloud iam service-policy-create sample-sid --roles Writer --service-name instructlab
   ```
   {: pre}

1. Create a service ID API key:

   ```sh
   ibmcloud iam service-api-key-create sample-sid-key sample-sid
   ```
   {: pre}

   The API key is shown only once when it is created. Copy the API key and save it in a secure location.
   {: note}

   To save the API key directly to a file when it is created, use the `--file` option:

   ```sh
   ibmcloud iam service-api-key-create sample-sid-key sample-sid --file <file_path>
   ```
   {: pre}

   Alternatively, you can output the API key details in JSON format by using the `--output json` option:

   ```sh
   ibmcloud iam service-api-key-create sample-sid-key sample-sid --output json
   ```
   {: pre}

## Creating a service ID and API key by using the API
{: #inf-create-api-key-api}
{: api}

You can create and manage service IDs, API keys, and access policies programmatically by using the IAM APIs:

* [Creating a service ID](/docs/iam?topic=iam-serviceids&interface=api)
* [Creating a service ID API key](/docs/iam?topic=iam-serviceidapikeys&interface=api)
* [IAM Identity Services API reference](/docs/apis/iam-identity-token-api)
* [IAM Policy Management API reference](/docs/apis/iam-policy-management#create-policy)

## Next steps
{: #inf-create-api-key-next-steps}

* See [Authenticating to the API](/docs/inference?topic=inference-inf-auth) to use your API key or retrieve a bearer token.
* See [Listing models](/docs/inference?topic=inference-inf-list-models) to explore available models.
* See [Working with chat completions](/docs/inference?topic=inference-inf-chat-completions) to generate responses.
* See [Managing IAM access](/docs/inference?topic=inference-iam) to configure roles and permissions.
