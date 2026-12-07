---

copyright:
  years: 2025, 2026
lastupdated: "2026-12-07"

keywords: release notes

subcollection: inference

content-type: release-note

---

{{site.data.keyword.attribute-definition-list}}


# Release notes for {{site.data.keyword.short_name}}
{: #release-notes}

Use the release notes to learn about the latest changes to the documentation that are grouped by month.
{: shortdesc}

Looking for {{site.data.keyword.cloud_notm}} status, platform announcements, security bulletins, or maintenance notifications? See [{{site.data.keyword.cloud_notm}} status](https://cloud.ibm.com/status?selected=status).
{: tip}

## December 2026
{: #Dec26}

### 02 December 2026
{: #02dec26}
{: release-note}

Anthropic-compatible Messages API
:   You can now interact with foundation models by using the Anthropic Messages API specification in addition to OpenAI-compatible Chat Completions API. The Messages API supports structured multi-turn conversations, system prompts, server-sent events (SSE) streaming, and client-defined tool use. For more information, see [Working with the Messages API](/docs/inference?topic=inference-inf-messages).

## October 2026
{: #oct26}

### 05 October 2026
{: #05oct26}
{: release-note}

Private endpoints with virtual private endpoint gateways
:   You can now connect to Red Hat AI Inference from your VPC over the {{site.data.keyword.cloud_notm}} private network by using a virtual private endpoint (VPE) gateway. The private endpoint is available in the Washington DC (`us-east`) region and uses the same API and authentication as the public endpoint. For more information, see [Using virtual private endpoints for VPC to privately connect to Red Hat AI Inference](/docs/inference?topic=inference-vpe-connection).

Create embeddings with Red Hat AI Inference
:   You can now use Red Hat AI Inference to generate text embeddings. Embeddings convert text into numerical vectors that capture semantic meaning, enabling semantic search, similarity comparisons, and retrieval-augmented generation (RAG) workflows. For more information, see [What is embedding?](/docs/inference?topic=inference-about#embedding) and [Improving chat completions with vector embeddings and RAG](/docs/inference?topic=inference-embeddings-rag).


## July 2026
{: #july26}

### 14 July 2026
{: #8july26}
{: release-note}

Model alignment is deprecated
:   {{site.data.keyword.instructlab_short}} model alignment, synthetic data generation, and taxonomy management features are deprecated and will be removed on 25 September 2026. To continue model customization and alignment workflows, migrate to {{site.data.keyword.redhat_openshift_full}} AI On OpenShift. [Learn more about {{site.data.keyword.redhat_openshift_full}} AI](/docs/openshift?topic=openshift-ai-addon-about){: external}.

## June 2026
{: #june26}

### 25 June 2026
{: #25june26}
{: release-note}

New models available
:   Two new models are now available for inference: `gemma-4-31b-it` and `granite-4-1-30b`. To view all available models, open your project in [{{site.data.keyword.instructlab_short}}](/inference/projects){: external} and click **Model catalog**.

## May 2026
{: #may26}

### 22 May 2026
{: #22may26}
{: release-note}

Inference is now generally available
:   You can now use {{site.data.keyword.instructlab_short}} to run inference workloads in production. Use industry-standard OpenAI compatible APIs for chat completions to integrate inference capabilities into your applications. A playground is now available in the console where you can test different inference settings and configurations before moving to production. For more information, see [Getting started](/docs/inference?topic=inference-getting-started).


## April 2026
{: #apr26}

### 23 April 2026
{: #23apr26}
{: release-note}

Inference with Red Hat AI on {{site.data.keyword.cloud_notm}} (Beta)
:   You can now use inference to interact with foundation models and evaluate AI-powered responses for your applications. The inference feature provides industry-standard OpenAI compatible APIs for chat completions and model management. This beta feature is available for evaluation and testing purposes. To get access to the beta, send an email to `instructlab@ibm.com`. For more information, see [Working with chat completions](/docs/inference?topic=inference-inf-chat-completions&interface=ui).

## October 2025
{: #oct25}


### 10 October 2025
{: #10oct25}
{: release-note}

{{site.data.keyword.short_name}} CLI plug-in version 0.0.26
:   Version 0.0.26 of the plug-in adds file size limits. Each of the skills and knowledge documents must be less than 100 GB in size. The cumulative size of all the skills and knowledge JSON files must be less than 400 GB.

## September 2025
{: #sept25}

### 23 September 2025
{: #23aug25}
{: release-note}

Version 1.5 of {{site.data.keyword.product_name}} is available
:   For the best results, run training on newly generated synthetic data with version 1.5.
:   For more information, see the [release notes](https://redhat.atlassian.net/browse/RHELAI-4993){: external}, the [RHEL AI documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux_ai/1.5/html/release_notes/rhelai_release_notes#rhelai_release_notes){: external} and the [known issues](https://redhat.atlassian.net/browse/RHELAI-3604){: external}

New base model
:   {{site.data.keyword.product_name}} now uses the `granite-3.1-8b-starter-v2.1` model. For more information, see the [model specifications](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux_ai/1.5/html/building_and_maintaining_your_environment/download_models){: external}.


## August 2025
{: #aug25}


### 22 August 2025
{: #2aug25}
{: release-note}

New! Import your own training data
:   You can now import your own training data for training models. When you import your own training data, you can specify previously generated data IDs, or add knowledge and skills files to a data generation job by uploading files from {{site.data.keyword.cos_short}} or your local machine.

New! Taxonomy validation
:   When you upload a taxonomy to {{site.data.keyword.short_name}}, it's now checked for formatting and syntax errors. Also, if you reference external knowledge documents in your `qna.yaml` files, {{site.data.keyword.short_name}} checks for access to those files. Additionally, {{site.data.keyword.short_name}} checks for the proper service authorizations for services like {{site.data.keyword.cos_short}} and {{site.data.keyword.secrets-manager_short}}.

{{site.data.keyword.short_name}} CLI plug-in version `0.0.24`
:   Version `0.0.24` of the plug-in adds support for importing your own training data to the `data generate` command.

## May 2025
{: #may25}


### 09 May 2025
{: #09may25}
{: release-note}


New! Private repo support
:   You can now use {{site.data.keyword.secrets-manager_short}} to give {{site.data.keyword.short_name}} access to your taxonomy knowledge documents in private repositories or GitHub Enterprise repositories. You can enable private repository access when uploading your taxonomy in the console or by using the CLI. For information, see [Getting started with {{site.data.keyword.short_name}}](/docs/inference?topic=inference-getting-started&interface=ui).



## April 2025
{: #apr25}


### 24 April 2025
{: #24apr25}
{: release-note}


Introducing {{site.data.keyword.instructlab_full_notm}}!
:   Get ready to dive into AI! InstructLab is an open source project from IBM and Red Hat to be a cost-effective entry point into the world of machine learning.
