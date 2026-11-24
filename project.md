---

copyright:
  years: 2025, 2026
lastupdated: "2026-11-24"

keywords: ai, project

subcollection: inference

---

{{site.data.keyword.attribute-definition-list}}


# Creating projects for {{site.data.keyword.short_name}}
{: #project}

Complete the following steps to create an {{site.data.keyword.short_name}} project.
{: shortdesc}

## Before you begin
{: #project-prereq}

* Create a Pay-As-You-Go or Subscription {{site.data.keyword.cloud_notm}} account. Trial accounts are not supported. For more information or to upgrade your account, see [Account types](/docs/account?topic=account-accounts-types).

* Ensure that you have the required IAM access roles to create projects. You need the Editor or Administrator platform management role on the {{site.data.keyword.instructlab_short}} service to create service instances. You also need the Viewer role or greater on the target resource group. For more information, see [Managing IAM access for {{site.data.keyword.short_name}}](/docs/inference?topic=inference-iam).

* Download and install the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-getting-started).{: cli}

## Creating projects for {{site.data.keyword.short_name}} by using the console
{: #project-create-ui}
{: ui}


1. Navigate to [{{site.data.keyword.short_name}} in the console](https://cloud.ibm.com/inference/overview).




1. Click **Create project**.

1. Provide the following details:

    Name
    :   Give your {{site.data.keyword.instructlab_short}} project a name.

    Resource group
    :   Select the resource group where you want to create your project.

    Tags and Access management tags
    :   Enter any tags or access management tags that you want to use. Tags can help you organize your resources.

1. Accept the license agreement and click **Create**.

After your project is created, the project details page is shown.



## Creating projects for {{site.data.keyword.short_name}} by using the CLI
{: #project-create-cli}
{: cli}

1. Log in to your {{site.data.keyword.cloud_notm}} account from the CLI.

    

    ```sh
    ibmcloud login -r us-east
    ```
    {: pre}

    

1. If you have more than one account, you are prompted to select which account to use. Follow the prompts or use the target command to select your {{site.data.keyword.cloud_notm}} account.

    ```sh
    ibmcloud target -c <account_id>
    ```
    {: pre}

1. Target a resource group for the project.

    ```sh
    ibmcloud target -g <resource_group>
    ```
    {: pre}

    Example:
    ```sh
    ibmcloud target -g Default
    ```
    {: pre}

1. Run the following command to create a project.

```sh
ibmcloud resource service-instance-create <project_name> instructlab instructlab-pricing-plan us-east
```
{: pre}


## Next steps
{: #whats-next-projects}

* See [Creating a service ID API key](/docs/inference?topic=inference-inf-create-api-key) to authenticate requests.
* See [Assigning access](/docs/inference?topic=inference-iam) to grant the IAM roles that are required to use the service.
* See [Authenticating to the API](/docs/inference?topic=inference-inf-auth) to use your API key or retrieve a bearer token.
* See [Listing models](/docs/inference?topic=inference-inf-list-models) to explore available models.
* See [Working with chat completions](/docs/inference?topic=inference-inf-chat-completions) to generate responses.
* See [Creating embeddings](/docs/inference?topic=inference-inf-create-embeddings) to convert text into vectors.
