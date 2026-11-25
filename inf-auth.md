---

copyright:
  years: 2025, 2026
lastupdated: "2026-11-25"

keywords: ai, inference, authentication, bearer token, api key

subcollection: inference

---

{{site.data.keyword.attribute-definition-list}}


# Authenticating to the API
{: #inf-auth}

Before you can make API calls to the {{site.data.keyword.instructlab_short}} service, you need to authenticate your requests. You can authenticate by using either an {{site.data.keyword.cloud_notm}} API key or a bearer token.
{: shortdesc}

## Before you begin
{: #inf-auth-prereqs}

* Create a Pay-As-You-Go or Subscription {{site.data.keyword.cloud_notm}} account. Trial accounts are not supported. For more information or to upgrade your account, see [Account types](/docs/account?topic=account-accounts-types).

* Create [a {{site.data.keyword.instructlab_short}} project](/docs/inference?topic=inference-project).

* Make sure the API key you are using to authenticate has the Writer role or greater on the {{site.data.keyword.instructlab_short}} service to run inference with models or to create embeddings. For more information, see [Managing IAM access](/docs/inference?topic=inference-iam).

## Authenticating by using an API key
{: #inf-auth-apikey}

You can authenticate directly with an {{site.data.keyword.cloud_notm}} API key by passing it in the `Authorization` header with the `Bearer` scheme on your API requests. Passing the API key directly is supported for all {{site.data.keyword.instructlab_short}} endpoints, without needing to exchange the API key for an IAM bearer token first.

The following example shows how to pass an API key in an API request:


```bash
curl https://us-east.rhai.ibm.com/v1/projects/<project_id>/inference/models \
  -H "Authorization: Bearer <api_key>"
```
{: pre}





Replace `<project_id>` with your project ID and `<api_key>` with your API key.

You can authenticate with an API key by using either a service ID API key or a user API key.

### Authenticating by using a service ID API key
{: #inf-auth-apikey-sid}

Using a service ID is the recommended method to manage and delegate access permissions. You can use a service ID API key to authenticate your requests. For details on creating a service ID and a service ID API key see [Creating a service ID API key](/docs/inference?topic=inference-inf-create-api-key).

### Authenticating by using a user API key
{: #inf-auth-apikey-user}

Alternatively, you can authenticate with a user API key. For more information, see [Managing user API keys](/docs/iam?topic=iam-userapikey).

## Authenticating by using a bearer token
{: #inf-auth-token}

Bearer tokens ensure secure access to your project's inference capabilities and are generated either from a service ID API key or a user API key. Bearer tokens expire after a set period, so they must be refreshed periodically.

The following example shows how to retrieve a bearer token.

```bash
curl -X POST "https://iam.cloud.ibm.com/identity/token" --header "Content-Type: application/x-www-form-urlencoded" --header "Accept: application/json" --data-urlencode "grant_type=urn:ibm:params:oauth:grant-type:apikey" --data-urlencode "apikey=<ibm_cloud_api_key>"
```
{: pre}

Replace `<ibm_cloud_api_key>` with your service ID API key or user API key.

The bearer token is the `access_token` in the response. These tokens have an expiration date and must be periodically refreshed.

```json
{"access_token":"xxxxx","refresh_token":"not_supported","token_type":"Bearer","expires_in":3600,"expiration":1770058324,"scope":"ibm openid"}
```
{: screen}
