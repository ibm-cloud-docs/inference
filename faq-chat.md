---

copyright:
  years: 2025, 2026

lastupdated: "2026-12-09"

keywords: red hat ai, chat, chat completions, faq, messages api, anthropic, openai

subcollection: inference

content-type: faq

---

{{site.data.keyword.attribute-definition-list}}


# FAQ for chat models
{: #faq-chat}


Frequently asked questions about chat models include questions about how to get started, available models, choosing an API, and customization. To find all of the FAQs for {{site.data.keyword.cloud}}, see our [FAQ library](/docs/faqs).
{: shortdesc}

<!--<qna:faq-chat>-->

## How do I get started with inference?
{: #faq-chat-start}
{: faq}

Getting started with inference is straightforward. First, create a {{site.data.keyword.short_name}} project and obtain your project ID. Then, authenticate using either a bearer token or an {{site.data.keyword.cloud_notm}} API key. Finally, use the OpenAI-compatible APIs or the Anthropic-compatible APIs to send messages to foundation models and receive generated responses from AI. You can test and refine your interactions in the console playground before integrating them into production applications. For detailed instructions, see [Getting started with {{site.data.keyword.short_name}}](/docs/inference?topic=inference-getting-started).

## What models are available for inference?
{: #faq-chat-models}
{: faq}

{{site.data.keyword.short_name}} provides access to multiple foundation models, including Granite models. Different models have different strengths, capabilities, and performance characteristics. You can list all available models using the API and choose the one that best fits your use case based on factors like response quality, speed, and cost considerations. You can also experiment with different models in the console playground to find the right fit for your application.

## Can I customize model behavior?
{: #faq-chat-customize}
{: faq}

Yes, you can customize model behavior by using system prompts (developer messages) to instruct the model on how to behave, adjusting parameters like temperature to control randomness, setting maximum token limits for responses, and managing conversation history by including previous messages in your requests. This flexibility allows you to tailor the model's responses to your specific use case without needing to train a custom model.

## Which API should I use to integrate models into my application?
{: #faq-chat-which-api}
{: faq}

Use the API that matches the SDK and request format your application already uses. {{site.data.keyword.short_name}} supports the OpenAI-compatible Chat Completions API and the Anthropic-compatible Messages API. The Chat Completions API uses the `/chat/completions` endpoint with OpenAI SDKs. The Messages API uses the `/messages` endpoint with Anthropic SDKs. The Messages API doesn't support image content blocks or server-side tools. For more information, see [Working with the Chat Completions API](/docs/inference?topic=inference-inf-chat-completions) and [Working with the Messages API](/docs/inference?topic=inference-inf-messages).

<!--</qna:faq-chat>-->
