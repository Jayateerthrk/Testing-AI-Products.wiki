## Non-deterministic output

In traditional functional testing, you ask this:
"Did the system produce the correct output?" 

But with AI, that question breaks down. The same PDF, submitted twice, can produce slightly different outputs — both are correct. The system is non-deterministic.

So the question shifts to this: 
"Did the system produce an acceptable output — one that a knowledgeable human would agree is good enough?"

This is called the oracle problem in AI testing — you often can't write a simple expected = actual validation. 

Instead, you define ranges, categories, and acceptance criteria.

Non-determinism is a feature, not a bug. 
LLMs use temperature sampling. That is, they do not always give identical output. Your job is not to expect identical outputs. But to define what "acceptable" looks like and verify the system's output is within that range.

### Four output categories. 
When the LLM extracts data from a PDF, every output falls into one of four buckets. 
You must know which bucket you are in before you conclude if it is pass or fail.

The 4 categories are:
1. **Correct** — exact or semantically equivalent match to what's in the PDF
2. **Acceptable variation** — worded differently but meaning is preserved (e.g. "25 mL" vs "25 millilitres")
3. **Incorrect** — wrong data that came from the PDF but was misread
4. **Hallucinated** — data that does not appear anywhere in the PDF

The first two are passes. 
The last two are bugs. Hallucination is more dangerous, depending on the domain.

Baseline PDFs are your foundation. 
Before you can test anything, you need a set of "golden PDFs" — carefully crafted test documents where you know exactly what every field should extract to. These are your truth anchors for all subsequent testing.

Run count matters. Because of non-determinism, a single test run is often insufficient. 
For critical extraction validation, run the same PDF 3–5 times and check whether the output is consistently in the acceptable category.

## What to test in this system?

Application has three layers, each with its own failure modes:

1. Layer 1: **Input Processing**: Can the system correctly read the PDF?
1. Layer 2: **LLM Extraction**: Can the LLM understand and pull the right data?
1. Layer 3: **Field Mapping**: Does the extracted data land in the right field in the UI?

A bug can hide in any of these three layers. Note that they need different testing techniques to uncover bugs.

