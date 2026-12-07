---

copyright:
  years: 2026
lastupdated: "2026-12-07"

keywords: instructlab, ai, inference, messages, anthropic, claude

subcollection: inference

---

{{site.data.keyword.attribute-definition-list}}


# Working with the Messages API
{: #inf-messages}

The Anthropic-compatible Messages API allows you to send messages to a foundation model and receive AI-generated responses. Use it to build conversational experiences, get answers to questions, generate content, or process natural language inputs. You can use standard Anthropic SDKs and request schemas to implement stateless multi-turn dialogue, real-time streaming with Server-Sent Events (SSE), and client-defined tool calling.
{: shortdesc}

The Messages API is supported at the following endpoints:

* `POST /v1/projects/<project_id>/inference/messages`
* `POST /v1/projects/<project_id>/inference/v1/messages`

For more information about the upstream specification, see the [Anthropic Messages API documentation](https://platform.claude.com/docs/en/api/messages){: external}.

To generate model responses by using the OpenAI-compatible Chat Completions API instead, see [Working with chat completions](/docs/inference?topic=inference-inf-chat-completions).
{: tip}

## Before you begin
{: #inf-messages-prereqs}

Before you can use the Messages API, complete the following prerequisites:

* Create a Pay-As-You-Go or Subscription {{site.data.keyword.cloud_notm}} account. Trial accounts are not supported. For more information, see [Account types](/docs/account?topic=account-accounts-types).
* Create [an {{site.data.keyword.instructlab_short}} project](/docs/inference?topic=inference-project).
* Make sure that you have the Writer role or greater on the {{site.data.keyword.instructlab_short}} service, or an IAM access policy granting the `instructlab.inference-messages.create` action. For more information, see [Managing IAM access](/docs/inference?topic=inference-iam&interface=ui).
* [Authenticate to the API](/docs/inference?topic=inference-inf-auth) to obtain an IAM bearer token or API key.
* Retrieve your project ID from the [{{site.data.keyword.instructlab_short}} projects page](/inference/projects).

## Generating a message response by using the API
{: #inf-messages-generate}

You can send a synchronous, non-streaming request to generate a model completion from conversation history. The Messages API accepts a `messages` array representing conversation turns between `user` and `assistant` roles, along with optional system instructions in the `system` parameter.

The Messages API does not store conversation history between calls. Clients must include previous conversational turns in the `messages` array of each request.
{: important}

The following example shows how to generate a message response with curl and the Anthropic Python SDK:



```sh
curl -X POST "https://us-east.rhai.ibm.com/v1/projects/<project_id>/inference/messages" \
  -H "Authorization: Bearer <bearer_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma-4-31b-it",
    "max_tokens": 256,
    "system": "You are a helpful and concise technical assistant.",
    "messages": [
      {
        "role": "user",
        "content": "Explain the concept of API rate limiting in one sentence."
      }
    ]
  }'
```
{: pre}
{: curl}

```python
from anthropic import Anthropic

client = Anthropic(
    api_key="<bearer_token>",
    base_url="https://us-east.rhai.ibm.com/v1/projects/<project_id>/inference",
)

message = client.messages.create(
    model="gemma-4-31b-it",
    max_tokens=256,
    system="You are a helpful and concise technical assistant.",
    messages=[
        {"role": "user", "content": "Explain the concept of API rate limiting in one sentence."}
    ],
)

print(message.content[0].text)
```
{: codeblock}
{: python}




The response includes the message ID, role, generated content blocks, stop reason, usage metrics (`input_tokens` and `output_tokens`), and IBM metadata:

```json
{
  "id": "b301a074-abc5-46b7-8d6d-314661918af1",
  "type": "message",
  "role": "assistant",
  "model": "gemma-4-31b-it",
  "content": [
    {
      "type": "text",
      "text": "API rate limiting controls the frequency of requests a client can make to a server within a specified time period to prevent overload and ensure fair usage."
    }
  ],
  "stop_reason": "end_turn",
  "usage": {
    "input_tokens": 28,
    "output_tokens": 31
  },
  "ibm_metadata": {
    "status": "completed"
  }
}
```
{: screen}

## Streaming message responses
{: #inf-messages-streaming}

To receive response tokens in real time as they are generated, set `"stream": true` in the request body. The server delivers events over a persistent connection using Server-Sent Events (SSE).

The event stream includes the following lifecycle events in order:

1. `message_start`: Emits the initial message object with role and metadata.
2. `content_block_start`: Signals the beginning of a new content block.
3. `content_block_delta`: Emits incremental text or payload chunks.
4. `content_block_stop`: Signals completion of the active content block.
5. `message_delta`: Emits final stop reason and usage statistics.
6. `message_stop`: Indicates the end of the message stream.

The following example shows how to stream message responses:



```sh
curl -X POST "https://us-east.rhai.ibm.com/v1/projects/<project_id>/inference/messages" \
  -H "Authorization: Bearer <bearer_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemma-4-31b-it",
    "max_tokens": 256,
    "stream": true,
    "messages": [
      {
        "role": "user",
        "content": "List three best practices for cloud security."
      }
    ]
  }'
```
{: pre}
{: curl}

```python
from anthropic import Anthropic

client = Anthropic(
    api_key="<bearer_token>",
    base_url="https://us-east.rhai.ibm.com/v1/projects/<project_id>/inference",
)

with client.messages.stream(
    model="gemma-4-31b-it",
    max_tokens=256,
    messages=[
        {"role": "user", "content": "List three best practices for cloud security."}
    ],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```
{: codeblock}
{: python}




## Using client-defined tools
{: #inf-messages-tools}

You can define custom tools in the `tools` array parameter to allow the model to select tools and provide structured arguments based on user input.

1. Submit a request with client tool definitions in the `tools` parameter.
2. When the model invokes a tool, it returns a `tool_use` content block containing `id`, `name`, and `input` parameters.
3. Execute the tool on your client application.
4. Return the result to the model in a subsequent turn with `role: "user"` and a `tool_result` content block referencing the matching `tool_use_id`.

Server-side tool execution is not supported. All tool calls must be handled and executed by your client application.
{: note}

## Unsupported features and error handling
{: #inf-messages-limitations}

The following capabilities are not supported in the initial release of the Messages API:

Image content blocks
:   Multimodal image blocks are not supported. If your request fails because it includes an image, see [Why does my Messages API request with an image fail?](/docs/inference?topic=inference-ts-messages-image-blocks)

Server-side tool execution
:   Anthropic server-hosted tools, such as bash execution or web search, are not supported. Client-defined tools remain fully supported. If your request fails because it specifies a server-side tool, see [Why does my Messages API request with a server-side tool fail?](/docs/inference?topic=inference-ts-messages-server-tools)
