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

Now, lets get in to details of 'What to Test'.

## ## What To Test
Note: These are high level scenarios. You can go deep in to testing.

### ### Testing Layer 1- Input Processing
Test every realistic kind of PDF a lab technician might upload:

* * Clean, digitally-created protocol PDF (the happy path)
* * Scanned PDF (the LLM may receive image text, not machine-readable text — does it degrade gracefully or silently extract garbage?)
* * PDF with multiple sections and tables (do tables get parsed correctly?)
* * Password-protected PDF
* * Very large PDF (50+ pages — does it time out?)
* * Corrupt or truncated PDF
* * PDF that is not a lab protocol at all (what does the system do?)
* * PDF in a non-English language (if applicable)
* * PDF with repeat data (duplicate the entire content in the PDF)
* * PDF in different languages (or mixed languages). Example: English, French, Chinese etc


### ### Testing Layer 2- LLM Extraction

This is crucial. 
For each field the system populates, test these:

* * Exact match scenarios — where the PDF states the value unambiguously (e.g. "Temperature: 37°C"). The LLM should extract this correctly nearly 100% of the time.
* * Ambiguous value scenarios — where the document states a range ("37–39°C") or uses conditionals ("if reagent A, use 25 mL; if reagent B, use 30 mL"). What does the LLM populate? Is that behavior documented and acceptable?
* * Missing field scenarios — where the protocol simply doesn't mention a field that the system expects. Does the field stay blank? Does it get a default? Does the LLM hallucinate something?
* * Conflicting information scenarios — where the same value appears twice in the PDF with different figures (a common real-world situation with version-tracked protocols). Which one does the LLM pick?
* * Units and formatting — "37°C" vs "98.6°F", "25mL" vs "25 ml" vs "25 millilitres". Does the system normalize these to the format the field expects?

### ### Testing Layer 3- Field Mapping

After extraction, verify that each extracted value lands in the right field.

* * Test every field individually and verify it maps to the correct destination
* * Test fields with similar names (e.g. if there's both a "Sample Volume" and a "Reagent Volume", does the LLM ever swap them?)
* * Test field character limits — does a long extracted value get truncated, or does it throw an error?
* * Test field type mismatches — if a field expects a number but the LLM extracts "approximately 25", what happens?



