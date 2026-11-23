---

copyright:
  years: 2025, 2026
lastupdated: "2026-11-23"

keywords: iam, access, add users, instructlab

subcollection: inference

---

{{site.data.keyword.attribute-definition-list}}

# Managing IAM access for {{site.data.keyword.short_name}}
{: #iam}

Access to {{site.data.keyword.instructlab_short}} projects for users in your account is controlled by {{site.data.keyword.cloud}} Identity and Access Management (IAM). Every user that accesses the {{site.data.keyword.instructlab_short}} service in your account must be assigned an access policy with an IAM role. Review the following roles, actions, and more to help determine the best way to assign access to {{site.data.keyword.instructlab_short}}.
{: shortdesc}

The access policy that you assign users in your account determines what actions a user can perform within the context of the service or specific project that you select. The allowable actions are customized and defined by the {{site.data.keyword.instructlab_short}} as operations that are allowed to be performed on the service. Each action is mapped to an IAM platform or service role that you can assign to a user.

Make sure you also have the Viewer role for the resource groups you want to use.
{: tip}

IAM access policies enable access at different levels. Some options include the following:

- Giving Reader or Writer access to a specific {{site.data.keyword.short_name}} project.
- Giving Reader or Writer access to a specific resource group that contains many {{site.data.keyword.short_name}} projects.
- Giving Reader or Writer access to the entire account that contains many resource groups with many {{site.data.keyword.short_name}} projects.
- Giving Viewer access to see the {{site.data.keyword.short_name}} projects within a resource group.
- Giving Editor access to create {{site.data.keyword.short_name}} projects.

If a specific role and its actions don't fit the use case that you're looking to address, you can [create a custom role](/docs/iam?topic=iam-custom-roles&interface=ui#custom-access-roles) and pick the actions to include.
{: tip}

Review the following tables that outline what types of tasks each role allows for when you're working with the {{site.data.keyword.instructlab_short}} service. Platform management roles enable users to perform tasks on service resources at the platform level, for example, assign user access to the service, create or delete projects, and bind projects to applications. Service access roles enable users access to {{site.data.keyword.instructlab_short}} and the ability to call the {{site.data.keyword.instructlab_short}}'s API.

{{_include-segments/actions.md}}

## Assigning access to {{site.data.keyword.short_name}} by using the console
{: #assign-access}
{: ui}

You can control which users (or groups of users) in your account access your {{site.data.keyword.instructlab_short}} resources. Follow these steps to assign access in the console.

There are two common ways to assign access:

Access policies per user
:   You can manage access policies per user from the **Manage** > **Access (IAM)** > **Users** page in the console. For information about the steps to assign IAM access, see [Managing access to resources in the console](/docs/iam?topic=iam-assign-access-resources&interface=ui#access-resources-console).

Access groups
:   Access groups are used to streamline access management by assigning access to a group once, then you can add or remove users as needed from the group to control their access. You manage access groups and their access from the **Manage** > **Access (IAM)** > **Access groups** page in the console. For more information, see [Assigning access to a group in the console](/docs/iam?topic=iam-groups&interface=ui#access_ag).

{{../iam/iam-mng-access.md#access-resources-console}}

{{../iam/iam-mng-access.md#access-to-resources-console}}

{{../iam/iam-mng-access.md#access-to-resource-group}}

## Assigning access to {{site.data.keyword.short_name}} by using the CLI
{: #assign-access-cli}
{: cli}

You can control which users or access groups in your account can access your {{site.data.keyword.instructlab_short}} resources.

There are two common ways to assign access:

Access policies per user
:   You can assign access policies to individual users.

Access groups
:   Access groups are used to streamline access management by assigning access to a group once, then you can add or remove users as needed from the group to control their access.

For step-by-step instructions for assigning, removing, and reviewing access, see [Assigning access to resources by using the CLI](/docs/iam?topic=iam-assign-access-resources&interface=ui#access-resources-cli).

Use `instructlab` for the service name. To find the role IDs, run the `ibmcloud iam roles` command. Also, use quotations around role names that are more than one word. For example, `"Service Configuration Reader"`.

To assign access to a service ID instead of a user, use `service-policy-create` instead of `user-policy-create`. Replace the user email address with the service ID name or UUID.
{: tip}

Example command to give a user the Writer role for a specific {{site.data.keyword.short_name}} project in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Writer --service-name instructlab --attributes "serviceInstance=<service_instance_id>"
```
{: pre}

Example command to give a user the Writer role for all {{site.data.keyword.short_name}} projects in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Writer --service-name instructlab
```
{: pre}

Example command to give a user the Editor role for a specific {{site.data.keyword.short_name}} project in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Editor --service-name instructlab --attributes "serviceInstance=<service_instance_id>"
```
{: pre}

Example command to assign the Administrator role for all {{site.data.keyword.short_name}} projects in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Administrator --service-name instructlab
```
{: pre}

Example command to assign the Viewer role to all resource groups in the account.

```sh
ibmcloud iam user-policy-create name@example.com --roles Viewer --resource-type resource-group
```
{: pre}

Example command to assign the Viewer role to a specific resource group.

```sh
ibmcloud iam user-policy-create name@example.com --roles Viewer --resource-type resource-group --resource RESOURCE_GROUP_ID
```
{: pre}

Example command to give the service ID `test` the Administrator role for the members of the resource group `sample-resource-group`.

```sh
ibmcloud iam service-policy-create test --roles Administrator --resource-group-name sample-resource-group
```
{: pre}

## Assigning access to {{site.data.keyword.short_name}} by using the API
{: #assign-access-api}
{: api}

There are two common ways to assign access:

Access policies per user
:   You can assign access policies to individual users.

Access groups
:   Access groups are used to streamline access management by assigning access to a group once, then you can add or remove users as needed from the group to control their access.

For step-by-step instructions for assigning, removing, and reviewing access, see [Assigning access to resources by using the API](/docs/iam?topic=iam-assign-access-resources&interface=api) or the [Create a policy API docs](/docs/apis/iam-policy-management#create-policy). Role cloud resource names (CRN) in the following table are used to assign access with the API.

Use `instructlab` for the service name, and refer to the Role CRN values table to ensure that you're using the correct value for the role. Review the following list of role CRNs.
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

```curl
curl -X POST 'https://iam.cloud.ibm.com/v1/policies' -H 'Authorization: Bearer $TOKEN' -H 'Content-Type: application/json' -d '{
  "type": "access",
  "description": "Writer role for InstructLab",
  "subjects": [
    {
      "attributes": [
        {
          "name": "iam_id",
          "value": "IBMid-123453user"
        }
      ]
    }'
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
          "value": "$ACCOUNT_ID"
        },
        {
          "name": "serviceName",
          "value": "instructlab"
        }
      ]
    }
  ]
}
```
{: curl}
{: codeblock}

{{../iam/iam-mng-access.md#access-resources-api}}

{{../iam/iam-mng-access.md#access-resourcegroups-api}}
