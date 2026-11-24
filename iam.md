---

copyright:
  years: 2025, 2026
lastupdated: "2026-11-24"

keywords: iam, access, roles, add users, service id, api key

subcollection: inference

---

{{site.data.keyword.attribute-definition-list}}

# Managing IAM access for {{site.data.keyword.short_name}}
{: #iam}

Access to {{site.data.keyword.instructlab_short}} projects for users in your account is controlled by {{site.data.keyword.cloud}} Identity and Access Management (IAM). Every user who accesses the {{site.data.keyword.instructlab_short}} service in your account must be assigned an access policy with an IAM role. Review the following roles and actions to help determine the best way to assign access to {{site.data.keyword.instructlab_short}}.
{: shortdesc}

The access policy that you assign users in your account determines what actions a user can perform within the context of the service or specific project that you select. The {{site.data.keyword.instructlab_short}} service defines the allowable actions as operations that can be performed on the service. Each action is mapped to an IAM platform or service role that you can assign to a user.

IAM access policies enable access at different levels. Some options include the following:

- Giving Reader or Writer access to a specific {{site.data.keyword.short_name}} project.
- Giving Reader or Writer access to a specific resource group that contains many {{site.data.keyword.short_name}} projects.
- Giving Reader or Writer access to the entire account that contains many resource groups with many {{site.data.keyword.short_name}} projects.
- Giving Viewer access to see the {{site.data.keyword.short_name}} projects within a resource group.
- Giving Editor access to create {{site.data.keyword.short_name}} projects.

Review the following tables that outline what types of tasks each role allows for when you're working with the {{site.data.keyword.instructlab_short}} service. Platform management roles enable users to perform tasks on service resources at the platform level, for example, assign user access to the service, create or delete projects, and bind projects to applications. Service access roles give users access to {{site.data.keyword.instructlab_short}} and the ability to call the {{site.data.keyword.instructlab_short}} API.

Assign the Writer service access role to create chat completions. Assign the Reader service access role if you need only to view model information or read chat completions. Platform access roles are not required for service API access. To manage projects, make sure that you also have the Viewer role for the resource groups that you want to use.
{: tip}

{{_include-segments/actions.md}}

If a specific role and its actions don't fit the use case that you're looking to address, you can [create a custom role](/docs/iam?topic=iam-custom-roles&interface=ui#custom-access-roles) and pick the actions to include.
{: tip}

## Assigning access by using the console
{: #assign-access}
{: ui}

You can control which users (or groups of users) in your account access your {{site.data.keyword.instructlab_short}} resources. Follow these steps to assign access in the console.

If you create a service ID API key by using the project page, proper access is automatically assigned to interact with the service API. For more information, see [Creating a service ID and API key from your project](/docs/inference?topic=inference-inf-create-api-key#inf-create-api-key-project-ui).
{: tip}

There are two common ways to assign access:

Access policies per user
:   You can manage access policies per user from the **Manage** > **Access (IAM)** > **Users** page in the console. For information about the steps to assign IAM access, see [Managing access to resources in the console](/docs/iam?topic=iam-assign-access-resources&interface=ui#access-resources-console).

Access groups
:   Access groups streamline access management. You assign access to a group once, and then you add or remove users from the group as needed to control their access. You manage access groups and their access from the **Manage** > **Access (IAM)** > **Access groups** page in the console. For more information, see [Assigning access to a group in the console](/docs/iam?topic=iam-groups&interface=ui#access_ag).

{{../iam/iam-mng-access.md#access-resources-console}}

{{../iam/iam-mng-access.md#access-to-resources-console}}

{{../iam/iam-mng-access.md#access-to-resource-group}}

## Assigning access by using the CLI
{: #assign-access-cli}
{: cli}

### Before you begin
{: #assign-access-cli-prereq}

Download and install the [{{site.data.keyword.cloud_notm}} CLI](/docs/cli?topic=cli-getting-started).

### Access options
{: #assigning-access}

You can control which users or access groups in your account can access your {{site.data.keyword.instructlab_short}} resources.

There are two common ways to assign access:

Access policies per user
:   You can assign access policies to individual users.

Access groups
:   Access groups streamline access management. You assign access to a group once, and then you add or remove users from the group as needed to control their access.

Use `instructlab` for the service name.
{: tip}

### Example commands for service IDs
{: #example-commands-service-ids}

Example command to give service ID `test` the Writer role for a specific {{site.data.keyword.short_name}} project in the account.

```sh
ibmcloud iam service-policy-create test --roles Writer --service-name instructlab --attributes "serviceInstance=<service_instance_id>"
```
{: pre}

Example command to give service ID `test` the Reader role for all {{site.data.keyword.short_name}} projects in the account.

```sh
ibmcloud iam service-policy-create test --roles Reader --service-name instructlab
```
{: pre}

### Example commands for users
{: #example-commands-users}

To manage projects, make sure that the user has the Viewer role or greater on the target resource group.
{: tip}

Example command to assign user `name@example.com` the Viewer role to all resource groups in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Viewer --resource-type resource-group
```
{: pre}

Example command to assign user `name@example.com` the Viewer role to a specific resource group.

```sh
ibmcloud iam user-policy-create name@example.com --roles Viewer --resource-type resource-group --resource <resource_group_id>
```
{: pre}

Example command to assign user `name@example.com` the Editor role for a specific {{site.data.keyword.short_name}} project in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Editor --service-name instructlab --attributes "serviceInstance=<service_instance_id>"
```
{: pre}

Example command to assign user `name@example.com` the Administrator role for all {{site.data.keyword.short_name}} projects in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Administrator --service-name instructlab
```
{: pre}

To learn more about assigning, removing, and reviewing access, see [Assigning access to resources by using the CLI](/docs/iam?topic=iam-assign-access-resources&interface=cli#access-resources-cli).


## Assigning access by using the API
{: #assign-access-api}
{: api}

There are two common ways to assign access:

Access policies per user
:   You can assign access policies to individual users.

Access groups
:   Access groups streamline access management. You assign access to a group once, and then you add or remove users from the group as needed to control their access.

For step-by-step instructions for assigning, removing, and reviewing access, see [Assigning access to resources by using the API](/docs/iam?topic=iam-assign-access-resources&interface=api) or the [Create a policy API docs](/docs/apis/iam-policy-management#create-policy). Role Cloud Resource Names (CRNs) in the following table are used to assign access with the API.

Use `instructlab` for the service name, and refer to the following table to ensure that you're using the correct CRN for the role.
{: tip}

| Role | CRN |
| --- | --- |
| Reader | `crn:v1:bluemix:public:iam::::serviceRole:Reader` |
| Writer | `crn:v1:bluemix:public:iam::::serviceRole:Writer` |
| Manager | `crn:v1:bluemix:public:iam::::serviceRole:Manager` |
| Viewer | `crn:v1:bluemix:public:iam::::role:Viewer` |
| Operator | `crn:v1:bluemix:public:iam::::role:Operator` |
| Editor | `crn:v1:bluemix:public:iam::::role:Editor` |
| Administrator | `crn:v1:bluemix:public:iam::::role:Administrator` |
| Service Configurator Reader | `crn:v1:bluemix:public:iam::::role:ConfigReader` |
| Key Manager | `crn:v1:bluemix:public:resource-controller::::role:KeyManager` |
{: caption="IAM role CRNs" caption-side="bottom"}

The following example assigns the `Writer` role for `instructlab`.

```bash
curl -X POST "https://iam.cloud.ibm.com/v1/policies" -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
  "type": "access",
  "description": "Writer role for Red Hat AI Inference",
  "subjects": [
    {
      "attributes": [
        {
          "name": "iam_id",
          "value": "IBMid-123453user"
        }
      ]
    }
  ],
  "roles":[
    {
      "role_id": "crn:v1:bluemix:public:iam::::serviceRole:Writer"
    }
  ],
  "resources":[
    {
      "attributes": [
        {
          "name": "accountId",
          "value": "<account_id>"
        },
        {
          "name": "serviceName",
          "value": "instructlab"
        }
      ]
    }
  ]
}'
```
{: codeblock}
{: curl}

{{../iam/iam-mng-access.md#access-resources-api}}

{{../iam/iam-mng-access.md#access-resourcegroups-api}}

## Next steps
{: #whats-next-iam}

After assigning access, users can run inference with models. To authenticate programmatically, [create a service ID API key](/docs/inference?topic=inference-inf-create-api-key). For more information about running inference, see [Working with chat completions](/docs/inference?topic=inference-inf-chat-completions).
