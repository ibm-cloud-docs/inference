---

copyright:
  years: 2026
lastupdated: "2026-12-07"

keywords: messages, image, image content block, multimodal, bad request, 400, invalid_request, H3A7FG

subcollection: inference

content-type: troubleshoot

---

{{site.data.keyword.attribute-definition-list}}


# Why does my Messages API request with an image fail?
{: #ts-messages-image-blocks}
{: troubleshoot}
{: support}

When you submit a request to the Messages API that includes an image, the request fails with an `HTTP 400 Bad Request` error.
{: shortdesc}

You receive an `HTTP 400 Bad Request` error response with the error ID `H3A7FG` and the error type `invalid_request`. The error message is as follows:
{: tsSymptoms}

```text
Image content blocks are not supported. Remove all image content blocks from the request and try again.
```
{: screen}

The Messages API does not support multimodal image content blocks. If any message in your request includes an image content block, the API rejects the entire request.
{: tsCauses}

Remove all image content blocks from the `messages` array in your request, and then submit the request again.
{: tsResolve}

Because the Messages API is stateless, check every turn that you include in the `messages` array, not only the most recent turn. An image content block in earlier conversation history also causes the request to fail.
