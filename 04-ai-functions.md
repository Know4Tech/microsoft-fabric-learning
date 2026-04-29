# 🤖 Transform and Enrich Data Seamlessly with AI Functions

> Session notes covering AI Functions in Microsoft Fabric — built-in LLM-powered functions you can call directly on DataFrame columns with a single line of Python code.

---

## What are AI Functions?

**AI Functions** are user-friendly, built-in functions in Microsoft Fabric that allow you to **transform and enrich data** using state-of-the-art Large Language Models (LLMs) — in just a **single line of code**.

**Key highlights:**
- Invoke LLMs directly on DataFrame columns without any model setup
- Available use cases: **summarization, translation, sentiment analysis**, entity extraction, grammar correction, and more
- Powered by **Azure OpenAI** under the hood

> ⚠️ *"This code uses AI. Always review output for mistakes."*

---

## Available AI Functions

| Function | What it does |
|---|---|
| `ai.similarity` | Calculate semantic similarity between two text columns |
| `ai.classify` | Categorize text into predefined or inferred classes |
| `ai.analyze_sentiment` | Detect sentiment (positive, negative, neutral) in text |
| `ai.extract` | Extract named entities (people, places, organizations, etc.) |
| `ai.fix_grammar` | Automatically correct grammar mistakes in text |
| `ai.summarize` | Summarize long text into a concise version |
| `ai.translate` | Translate text from one language to another |
| `ai.generate_response` | Answer custom user prompts using an LLM |

---

## Code Examples

### Example 1 — Similarity (`ai.similarity`)

Check how similar names are to their associated companies:

```python
# This code uses AI. Always review output for mistakes.
import pandas as pd

df = pd.DataFrame([
    ("Bill Gates",   "Microsoft"),
    ("Satya Nadella","Toyota"),
    ("Joan of Arc",  "Nike")
], columns=["names", "companies"])

df["similarity"] = df["names"].ai.similarity(df["companies"])
display(df)
```

**Expected output:** A new `similarity` column with a score showing how semantically related each name is to the company.

---

### Example 2 — Fix Grammar (`ai.fix_grammar`)

Automatically correct poorly written text:

```python
# This code uses AI. Always review output for mistakes.
import pandas as pd

df = pd.DataFrame([
    "There are an error here.",
    "She and me go weigh back. We used to hang out every weeks.",
    "The big picture are right, but you're details is all wrong."
], columns=["text"])

df["corrections"] = df["text"].ai.fix_grammar()
display(df)
```

**Expected output:** A new `corrections` column with grammatically corrected versions of each sentence.

---

## Why This Matters

Before AI Functions, enriching data with AI required:
- Setting up an Azure OpenAI resource manually
- Writing API call logic
- Handling authentication, rate limits, and error handling
- Parsing and mapping responses back to your DataFrame

Now with AI Functions, you get all of that in **one line**:

```python
df["sentiment"] = df["review_text"].ai.analyze_sentiment()
```

> 💡 **Perfect for use cases like:**
> - Analyzing customer support ticket sentiment
> - Extracting product names from unstructured text
> - Translating multilingual data into a single language
> - Summarizing long documents into key points
> - Cleaning messy user-generated text data

---

## Key Concepts Glossary

| Term | Definition |
|---|---|
| **AI Functions** | Built-in Fabric functions that apply LLM capabilities to DataFrame columns |
| **LLM** | Large Language Model — an AI model trained on vast text data (e.g., GPT-4) |
| **Semantic similarity** | How closely related two pieces of text are in meaning, not just exact words |
| **Sentiment analysis** | Determining whether text expresses a positive, negative, or neutral emotion |
| **Named entity extraction** | Identifying and classifying proper nouns (people, places, orgs) in text |
| **DataFrame** | A tabular data structure (rows and columns) used in Python with pandas/PySpark |
| **Azure OpenAI** | Microsoft's managed service for accessing OpenAI models (GPT-4, etc.) |

---

## Personal Notes & Reflections

> *(Add your own notes, questions, and reflections here)*

**Things to explore further:**
- [ ] Can AI Functions be used inside Dataflow Gen2 or only in Notebooks?
- [ ] Is there a cost per call to AI Functions (since they use Azure OpenAI)?
- [ ] What languages does `ai.translate` support?
- [ ] Can `ai.generate_response` use a custom system prompt?
- [ ] How does `ai.extract` handle multiple entity types at once?

---

*Last updated: April 2026*
