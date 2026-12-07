---

copyright:
  years: 2026
lastupdated: "2026-12-07"

keywords: messages, tools, server-side tool, server-hosted tool, tool_choice, bad request, 400, invalid_request, HLPI9P

subcollection: inference

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}


# Why does my Messages API request with a server-side tool fail?
{: #ts-messages-server-tools}
{: troubleshoot}
{: support}

When you submit a request to the Messages API that specifies a server-side tool, the request fails with an `HTTP 400 Bad Request` error.
{: shortdesc}

You receive an `HTTP 400 Bad Request` error response with the error ID `HLPI9P` and the error type `invalid_request`. The error message is as follows:
{: tsSymptoms}

```text
Server-side tool execution is not supported. Use tool_choice 'auto' or 'any' with client-defined tools only.
```
{: screen}

The Messages API does not support Anthropic server-hosted tools, such as bash execution or web search. If your request specifies a server-side tool, the API rejects the request. Client-defined tools are fully supported.
{: tsCauses}

Remove any server-side tools from the `tools` parameter in your request. Instead, define your own tools, and set `tool_choice` to `auto` or `any`. Your client application must run the tools and return the results to the model.

For more information about defining tools and returning results, see [Using client-defined tools](/docs/inference?topic=inference-inf-messages#inf-messages-tools).
{: tsResolve}
