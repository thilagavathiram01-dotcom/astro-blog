---
title: "How to Use Structured Outputs with the Gemini API"
description: "Practical guide to Gemini API structured outputs: JSON schemas, Pydantic examples, Interactions API vs generateContent, and production tips."
pubDate: 2026-11-30T11:00:00
heroImage: "https://images.unsplash.com/photo-1754548930550-be9fa88874f4?auto=format&fit=crop&w=1200&h=630&q=80"
tags: ["gemini", "ai-tools", "tutorials", "how-to", "developer", "google"]
noindex: false
---

Structured outputs let Gemini return data that matches a schema you define. Instead of parsing free text, you get valid JSON every time. This is useful for data extraction, classification, and feeding results into other systems or agents.

The feature works across Gemini 4 models (Hydrogen, Neon, Carbon, Argon) and earlier ones that support it. You define the shape with JSON Schema, Pydantic in Python, or Zod in JavaScript. The API enforces the structure during generation.

For model selection and thinking levels, see our guide on [using Gemini 4 Neon in the API](/blog/gemini-4-neon-api-guide/).

## Why structured outputs matter

Free-form text works for people. Code needs predictable shapes. Without a schema, models sometimes wrap JSON in markdown, invent extra fields, or use the wrong types. Structured outputs compile your schema into a constrained generation process. The result is syntactically valid JSON that follows the order and types you specify.

Common uses include pulling names, dates, and amounts from invoices, tagging support tickets by category and urgency, or returning tool arguments that match an exact interface. Google notes that you should still validate the final output in your application, because the guarantee covers syntax, not semantic correctness.

![Multiple computer screens displaying code under neon lighting](https://images.unsplash.com/photo-1759661990336-51bd4b951fea?auto=format&fit=crop&w=800&q=80)

## Basic setup with the Interactions API

The Interactions API is the current default for new work. Pass `response_format` with `mime_type` set to `application/json` and a `schema`. The schema can come from `model_json_schema()` on a Pydantic class.

Install the SDK if needed:

```bash
pip install --upgrade google-genai pydantic
```

Here is a simple extractor for a recipe:

```python
from google import genai
from pydantic import BaseModel, Field
from typing import List, Optional

class Ingredient(BaseModel):
    name: str = Field(description="Name of the ingredient.")
    quantity: str = Field(description="Quantity including units.")

class Recipe(BaseModel):
    recipe_name: str
    prep_time_minutes: Optional[int] = None
    ingredients: List[Ingredient]
    instructions: List[str]

client = genai.Client()

prompt = "Extract the recipe from this text: ..."  # your source text

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input=prompt,
    response_format={
        "type": "text",
        "mime_type": "application/json",
        "schema": Recipe.model_json_schema(),
    },
)

recipe = Recipe.model_validate_json(interaction.output_text)
print(recipe.recipe_name)
```

The same pattern works in JavaScript with Zod or a plain schema object. On the legacy generateContent endpoint you set `response_mime_type` and `response_json_schema` (or pass a Pydantic class in newer SDKs and read `response.parsed`).

## Schema design tips

Keep schemas flat when possible. Deep nesting or large numbers of optional fields and enums can hit internal state limits and return a 400 error. Move non-structural rules into field descriptions or the system prompt, then validate them yourself.

Supported types include string, number, integer, boolean, object, array, and null (via a type array). You can use enum, format (date-time, date, time), minimum/maximum, and minItems/maxItems. Recursive structures are possible with `$ref` and `$defs` if you keep the recursion optional. Large enums or many `anyOf` branches increase the chance of rejection—trim them or move the constraint into the prompt.

Short property names help. Mark fields required where you can, and allow null for truly optional ones. The model emits keys in schema order.

![Programmer working at a multi-monitor desk](https://images.unsplash.com/photo-1753715613434-9c7cb58876b9?auto=format&fit=crop&w=800&q=80)

## Streaming and tools

Structured outputs stream as valid partial JSON. You can concatenate chunks and parse the complete object when the stream finishes. This works for both Interactions and generateContent.

You can combine structured outputs with tools such as Google Search grounding, code execution, file search, or function calling on Gemini 3 and later models. The final answer still follows your schema while intermediate tool calls use their own parameter shapes.

## Production considerations

Always validate the parsed object. The API guarantees well-formed JSON that matches the schema types and required fields, but values can still be wrong for the domain. Add application-level checks for ranges, enums, or business rules.

Thinking tokens still count as output. Higher thinking levels can improve extraction quality on ambiguous text at the cost of latency and tokens. Start with the model’s default and measure on your data.

If a schema is rejected, simplify it: flatten objects, shorten names, reduce optionality, or move bounds into the prompt. For pure yes/no or scored decisions with calibrated probabilities and zero output tokens, Google points to the Decisions API instead.

<div class="video-embed">
  <iframe src="https://www.youtube.com/embed/JFwI3CDHNpQ"
    title="Structured Output | Part 3 | Gemini API Series"
    frameborder="0"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    allowfullscreen loading="lazy"></iframe>
</div>

## Conclusion

Structured outputs remove the fragile parsing layer between Gemini and your code. Define a clear schema with Pydantic or JSON Schema, pass it in `response_format` on the Interactions API (or the equivalent config on generateContent), and receive type-safe results. Keep schemas practical, validate in your application, and pair the feature with the right Gemini 4 model for the task.

Official sources:
- [Structured outputs (Interactions API)](https://ai.google.dev/gemini-api/docs/structured-output)
- [Gemini API documentation](https://ai.google.dev/gemini-api/docs)
- [Pydantic documentation](https://docs.pydantic.dev/)
