# Web Mining and Applied NLP Project Report

Web Mining and Applied NLP | Project 06 | Example Report

## Example Project

### Overview

This project introduces a complete
natural language processing pipeline
for analyzing text extracted from web documents.

The objective is to acquire HTML,
validate document structure,
extract and clean text,
engineer NLP features,
analyze vocabulary patterns,
and persist the results.

The project extends the earlier EVTL architecture
by introducing an explicit Analyze stage.

The resulting architecture is
Extract, Validate, Transform, Analyze, Load (EVTAL).

### Tools and Methods

The project uses:

- Python for pipeline orchestration and processing.
- Requests for retrieving HTML documents.
- BeautifulSoup for parsing and extracting HTML content.
- spaCy for tokenization and linguistic text processing.
- Pandas for structured data transformation.
- Token counts and type-token ratios for describing vocabulary.
- Matplotlib for token frequency visualizations.
- WordCloud for visual exploration of vocabulary.
- CSV for persistent output.
- Logging for execution records.
- Ruff, ty, and pytest for code verification.
- Zensical and GitHub Pages for published documentation.

The example retrieves an academic paper's
abstract page from arXiv.

The pipeline implements five stages:

- **Extract** - retrieve HTML and preserve the raw document.
- **Validate** - verify the expected HTML structure.
- **Transform** - extract metadata, clean text, and engineer NLP features.
- **Analyze** - compute token frequencies and create visualizations.
- **Load** - save the processed dataset to a CSV file.

The Transform stage uses spaCy
with the `en_core_web_sm` English language model.

The example calculates token counts,
unique token counts, type-token ratios,
and other derived text features.

The Analyze stage produces a token frequency chart
and a word cloud.

### Verification

A successful execution displays:

    Pipeline executed successfully!

The pipeline records execution details in a project log.

The following artifacts are created:

- `data/raw/case_raw.html` - original HTML document.
- `data/processed/case_processed.csv` - processed NLP dataset.
- `data/processed/case_top_tokens.png` - token frequency chart.
- `data/processed/case_wordcloud.png` - word cloud visualization.

These results demonstrate that the pipeline can
acquire, validate, transform, analyze,
and persist web text data.

Automated tests provide additional verification
of the pipeline's expected behavior.

### Interpretation

Natural language processing requires
more than extracting text from documents.

Text must be represented in ways
that support meaningful analysis.

Token frequencies describe recurring vocabulary,
while unique token counts and type-token ratios
provide measures of vocabulary diversity.

Visualizations help reveal dominant terms
and suggest questions for further investigation.

Preprocessing decisions affect these results.
Removing punctuation, normalizing text,
and filtering stopwords may reduce noise,
but can also remove meaningful linguistic information.

These techniques remain relevant
for inspectable NLP workflows,
even as modern language models provide
additional approaches to language understanding.

## Perform Initial Technical Modification

Be specific.
Plan an experiment and use the sections below to communicate it.
This is a small change to see if we can change something
mostly safe and still keep the application running:

### Changed

Replace this with a description of what you changed.

### Why

Replace this with a description of why you chose that.

### Predicted

Replace this with a description of what you expected would happen.

### What Happened

Replace this with a description of what you observed after making the change.
Did it match your prediction?
Briefly explain.

## Custom Project

Complete the sections that fit this project.
Leave the others for later.

### Question

Replace this with what you wanted to learn from the text.

### Source

Replace this with where the text came from and who wrote it.

### Acquisition and Validation

Replace this with how you collected the text and checked its structure.

### Cleaning

Replace this with your cleaning decisions and what they removed.

### Exploration

Replace this with the tokens, patterns, or measures you examined.

### Findings

Replace this with what you found. Include a chart or word cloud.

### Limitations

Replace this with what the results cannot tell you.

## Documentation Index

- **Home** - this landing page
- [**Project Instructions**](project-instructions.md)
- [**Glossary**](glossary.md)
- [**NLP Evolution**](nlp-evolution.md)

## Project Links

- [GitHub Repository](https://github.com/denisecase/nlp-06-nlp-pipeline)
- [Example Pipeline](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/pipeline_web_html.py)
- [Example Configuration](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/config.py)
- [Transform Stage](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/stage03_transform.py)
- [Analyze Stage](https://github.com/denisecase/nlp-06-nlp-pipeline/blob/main/src/nlp/stage04_analyze.py)

## Project Resources

- [Project Instructions](project-instructions.md)
- [NLP Evolution](nlp-evolution.md)
- [EPIC Workflows](https://professional-analytics.github.io/epic/)
- [Silent Helpers](https://github.com/pup-pack/templates/blob/main/docs/silent-helpers.md): why projects have so many files
