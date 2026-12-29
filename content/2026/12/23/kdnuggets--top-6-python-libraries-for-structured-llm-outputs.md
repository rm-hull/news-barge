---
title: Top 6 Python Libraries for Structured LLM Outputs
source_url: https://www.kdnuggets.com/top-6-python-libraries-for-structured-llm-outputs
source_site: KDnuggets
source_slug: kdnuggets
description: Compare six Python libraries that return typed objects from LLM responses
  using retries, constrained decoding, validators, and more.
image: https://www.kdnuggets.com/wp-content/uploads/kdn-bala-python-structured-llm-output-libraries.webp
published: '2026-12-23T00:00:00Z'
scraped_at: '2026-12-29T06:58:46Z'
categories:
- Technology & Software
- Science
people:
- Bala Priya
- Run
locations:
- Guardrails Hub
- India
- LangChain
organisations:
- API
- Guardrails AI
- LLM
- LangChain
- OpenAI
- Pydantic AI
---

# Top 6 Python Libraries for Structured LLM Outputs

Compare six Python libraries that return typed objects from LLM responses using retries, constrained decoding, validators, and more.

![Top 6 Python Libraries for Structured LLM Outputs](https://www.kdnuggets.com/wp-content/uploads/kdn-bala-python-structured-llm-output-libraries.webp)

You ask a large language model (LLM) for a record with specific fields, and it answers in text. Your application needs a typed object, so you add "return JSON" to the prompt and parse the reply with

```
json.loads()
```

. This (kind of) works until the model adds a closing sentence, drops a field, or wraps the JSON in a Markdown fence.

The libraries in this article tackle the problem at different points. Some check the response after it arrives and ask the model to try again. Some build typed outputs into an agent, and some restrict which tokens the model can pick as it generates. Others run validators over what comes back. Most of them take a **Pydantic** model as the schema, so you describe the shape once and reuse it.

Let's look at each library in turn, starting with Instructor.

## 1. Instructor

**Instructor** wraps your LLM client so that a call returns a validated Pydantic object. It fits extraction from hosted APIs, where you control the prompt and the schema but not the decoding.

Instructor covers the path from schema to validated object:

* Takes a Pydantic model through the

  ```
  response_model
  ```

  parameter, so one class defines both the request and the result
* Creates a client for OpenAI, Anthropic, Google, and more with

  ```
  instructor.from_provider()
  ```

  , which keeps your extraction code the same across providers
* Accepts

  ```
  Field
  ```

  descriptions that tell the LLM what each field should hold
* Sends validation errors back to the model when a field is missing or fails a custom

  ```
  field_validator
  ```
* Retries up to the number you set in

  ```
  max_retries
  ```
* Streams partial results and supports async clients

Start with the How Instructor turns LLM responses into Python objects guide. Then work through the tutorial series, which moves from basic extraction to validation techniques and knowledge graphs.

## 2. Pydantic AI

**Pydantic AI** is an agent framework from the Pydantic team. It fits projects where an agent calls tools and then returns a structured result.

Pydantic AI defines the output as part of the agent:

* Accepts an

  ```
  output_type
  ```

  such as a Pydantic model, dataclass,

  ```
  TypedDict
  ```

  , scalar, union, or list
* Offers three output modes: Tool Output (the default), Native Output through the provider's structured output feature, and Prompted Output, which injects the schema into the instructions and parses the reply
* Validates results with Pydantic and sends the model back to try again when an output validator raises

  ```
  ModelRetry
  ```
* Lets an output type be a function that the model calls with validated arguments
* Streams output with

  ```
  run_stream
  ```

  and

  ```
  stream_output
  ```

The Pydantic Model example builds a validated object from a one-line prompt. Read the output documentation before you pick a mode, since it explains how the three modes differ.

## 3. Outlines

**Outlines** constrains what a model can generate, so the output follows the type you pass in. It fits local and self-hosted models, where you control the decoding.

Outlines puts output types and model backends behind one interface:

* Accepts Python types such as

  ```
  int
  ```

  and

  ```
  float
  ```

  , multiple choice through

  ```
  Literal
  ```

  or

  ```
  Enum
  ```

  , JSON schemas from Pydantic models and dataclasses, regular expressions, and context-free grammars (CFGs)
* Wraps many backends, including **vLLM**,** Ollama**, OpenAI,** Transformers**,** llama.cpp**, and more
* Runs a model with a prompt and an output type in a single call
* Compiles an output type once through

  ```
  Generator
  ```

  , so repeated calls reuse it
* Streams output as it generates through

  ```
  model.streaming()
  ```

Not every output type works with every backend. Check the feature matrix on the models page before you commit to one. Install Outlines with

```
pip install 'outlines[transformers]'
```

, then follow the Getting Started guide. The named entity extraction example shows the approach on a pipeline task.

## 4. Guidance

**Guidance** constrains a model's output and lets ordinary Python control flow run in the middle of generation. It fits workflows where the next prompt depends on what the model just produced.

Guidance combines constraints and generation in one model object:

* Appends text and generation calls to an immutable model object with

  ```
  +
  ```

  , so a prompt reads as a Python expression
* Stores named results that you read back as

  ```
  lm["name"]
  ```
* Restricts output with

  ```
  select()
  ```

  for a fixed set of options and

  ```
  gen(regex=...)
  ```

  for a pattern
* Builds CFGs from functions decorated with

  ```
  @guidance(stateless=True)
  ```
* Generates JSON that matches a Pydantic model through

  ```
  guidance.json()
  ```

  , producing a stored string that you validate with

  ```
  model_validate_json()
  ```
* Fills in tokens that a grammar makes predictable, such as a closing tag, without a model forward pass
* Works with Transformers, llama.cpp, and OpenAI models

Guidance differs from the other libraries here because it can branch while the model is still generating. Each captured value is available the moment it's produced, so a plain Python

```
if
```

can send the model down a different prompt. The other libraries return a finished object, and any branching happens after the call.

Start with the introduction to Guidance tutorial to see constrained prompts and mid-generation branching.

## 5. Guardrails AI

**Guardrails AI** is a Python framework for building more reliable LLM applications. It has two jobs. Input and output guards check text for risks, and structured data generation returns typed objects.

Guardrails AI wraps an LLM call in a guard:

* Builds a

  ```
  Guard
  ```

  from validators such as

  ```
  RegexMatch
  ```

  ,

  ```
  CompetitorCheck
  ```

  , and

  ```
  ToxicLanguage
  ```

  , and attaches them with

  ```
  Guard().use(...)
  ```
* Gives each validator an

  ```
  on_fail
  ```

  action such as

  ```
  OnFailAction.EXCEPTION
  ```

  , which decides what happens when a validator returns a

  ```
  FailResult
  ```

  instead of a

  ```
  PassResult
  ```
* Generates structured data from a Pydantic

  ```
  BaseModel
  ```

  through

  ```
  Guard.for_pydantic()
  ```

  , using function calling when the LLM supports it and adding the schema to the prompt when it doesn't
* Applies validators to individual fields of that model, so each rule sits next to the field it checks

A schema describes the shape of a response, and validators check what the values say. That lets Guardrails AI enforce rules a schema can't express, such as banned content. Add it when the structure is already solved and the content still needs checking.

Start with the Guardrails AI README to see how

```
Guard
```

wraps LLM calls, then browse the Guardrails Hub to explore pre-built validators for structured data.

## 6. LangChain (Structured Output Feature)

**LangChain** returns structured results from its agents through the

```
response_format
```

argument of

```
create_agent
```

. It fits projects that are already built on LangChain.

LangChain gives agents two strategies for producing structured output:

* Accepts a

  ```
  ProviderStrategy
  ```

  , a

  ```
  ToolStrategy
  ```

  , or a bare schema, returning the parsed output under the

  ```
  structured_response
  ```

  key of the agent's final state
* Uses native structured output via

  ```
  ProviderStrategy
  ```

  (for providers such as OpenAI, Anthropic, Google, and more) or tool calling via

  ```
  ToolStrategy
  ```

  ; picks

  ```
  ProviderStrategy
  ```

  automatically for bare schemas when supported
* Supports Pydantic models, dataclasses,

  ```
  TypedDict
  ```

  , and strategy-wrapped JSON Schema dictionaries, retrying validation errors by default under

  ```
  ToolStrategy
  ```

Read the structured output guide for the strategy options and error-handling behavior.

## Wrapping Up

The table below lines up the six libraries by what each one does best:

| Library | Best For | Approach | Primary Schema Support |
| --- | --- | --- | --- |
| Instructor | Extraction from hosted LLM APIs | Pydantic model, validation, and retries | Pydantic  ``` BaseModel ``` |
| Pydantic AI | Agents with typed outputs | Agent framework with tool, native, or prompted output | Pydantic, dataclasses,  ``` TypedDict ```  , functions, unions |
| Outlines | Types, regex, and grammars on local models | Token-level constrained generation | Pydantic, dataclasses, regex,  ``` Literal ```  /  ``` Enum ```  , CFG |
| Guidance | Branching logic during generation | Constrained generation with Python control flow | Regex, CFG,  ``` select() ```  , JSON Schema |
| Guardrails AI | Rules on field values and risk checks | Validators attached to a Pydantic model | Pydantic  ``` BaseModel ```  + Hub validators |
| LangChain | Typed results from LangChain agents | ``` ProviderStrategy ```  or  ``` ToolStrategy ``` | Pydantic, dataclasses,  ``` TypedDict ```  , JSON Schema |

To add structured outputs to your own project, work through these steps:

1. Write the output as a Pydantic model, with a description on every field.
2. Check where your model runs. For a hosted API, start with Instructor, Pydantic AI, or LangChain. For a local or self-hosted model, start with Outlines or Guidance.
3. Run the same set of sample inputs through two candidates and count how many responses fail validation.
4. Add validators for the rules your schema can't express, using Guardrails AI or the validators in the library you picked.

Happy building!

**Bala Priya** is a developer, educator, and technical writer based in India. She writes about programming, data science, machine learning, and AI, with a focus on making complex technical ideas practical and approachable.
She creates tutorials, how-to guides, and deep dives that help developers build, solve problems, and understand complex technical concepts. Her technical interests include LLM applications, agentic AI, graph algorithms, computer vision, explainable AI, and ML systems.
When she’s not writing or coding, Bala is usually reading classic literature, epic fantasy, or speculative fiction. She also enjoys talking about books, learning new things, and sharing what she learns with the developer community.
