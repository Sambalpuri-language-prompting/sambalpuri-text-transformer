# Sambalpuri Text Transformer

**A context-aware, LLM-assisted approach to translating Standard Odia into natural spoken Sambalpuri (Kosli).**

This project adapts the context-aware prompting methodology described in *LLMs for Low-Resource Dialect Translation Using Context-Aware Prompting: A Case Study on Sylheti* (Prama, Danforth, and Dodds, 2025) to the Odia–Sambalpuri language pair.

Rather than asking a general-purpose language model to translate using its pretrained knowledge alone, the project grounds translation in Sambalpuri-specific linguistic material: grammar and morphology, an Odia–Sambalpuri vocabulary resource, documented negative constraints, and verified sentence examples. The intended result is a translation that reads like natural Sambalpuri, rather than Standard Odia with a few words substituted.

> **Project scope:** The prompt currently targets **Standard Odia → Sambalpuri (Kosli)**. Its required final output is **Roman-script Sambalpuri**. The repository contains the prompt and linguistic reference materials; it should not yet be treated as a packaged, standalone translation application or a trained neural machine-translation model.

---

## Contents

- [Motivation](#motivation)
- [Relationship to the Sylheti-CAP paper](#relationship-to-the-sylheti-cap-paper)
- [Project goals](#project-goals)
- [Translation workflow](#translation-workflow)
- [Repository contents](#repository-contents)
- [Using the project](#using-the-project)
- [Sambalpuri grammar module](#sambalpuri-grammar-module)
- [Translation and quality guidelines](#translation-and-quality-guidelines)
- [Evaluation plan](#evaluation-plan)
- [Current scope and limitations](#current-scope-and-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Research reference](#research-reference)

## Motivation

Large language models can produce fluent translations for many high-resource language pairs, but their output can become less reliable when the target is a regional language or a low-resource variety. A model may preserve the source language's vocabulary, morphology, syntax, or register even when the prompt asks for a dialectal translation.

For Odia-to-Sambalpuri translation, this can appear as:

- Standard Odia vocabulary being retained where a natural Sambalpuri equivalent exists.
- Odia verb endings, negation, postpositions, or honorific constructions leaking into the target sentence.
- Literal translations that preserve source-language word order but sound unnatural in Sambalpuri.
- Inconsistent Roman spellings or a mixture of Odia and Roman scripts.
- Expressions that are grammatically possible but do not match the intended meaning, register, or local usage.

The project addresses these issues by making Sambalpuri linguistic knowledge explicit in the translation instructions and reference material supplied to the language model.

## Relationship to the Sylheti-CAP paper

The project takes its **methodological inspiration** from:

**Prama, Tabia Tanzin, Christopher M. Danforth, and Peter Sheridan Dodds (2025).** *LLMs for Low-Resource Dialect Translation Using Context-Aware Prompting: A Case Study on Sylheti.* Proceedings of the Second Workshop on Bangla Language Processing (BLP-2025), pages 292–308. [ACL Anthology](https://aclanthology.org/2025.banglalp-1.24/) · [arXiv:2511.21761](https://arxiv.org/abs/2511.21761) · [DOI: 10.18653/v1/2025.banglalp-1.24](https://doi.org/10.18653/v1/2025.banglalp-1.24)

The paper introduces **Sylheti-CAP (Context-Aware Prompting)**. Its central design combines three elements in the prompt:

1. **Linguistic rulebook integration** — provide target-language grammar, morphology, and usage rules.
2. **Bilingual lexicon and idiom dictionary** — provide target-language lexical equivalents and context-sensitive expressions.
3. **Authenticity and fluency check** — ask the model to check its candidate translation for meaning preservation and natural target-language usage.

This repository adapts that structure to Sambalpuri:

| Sylheti-CAP component | Sambalpuri project adaptation |
|---|---|
| Sylheti linguistic rulebook | Sambalpuri grammar and morphology guidance, represented in `sambalpuri_grammar.py` and `prompt.md` |
| Bangla–Sylheti lexicon and idioms | Odia–Sambalpuri vocabulary comparison resource |
| Authenticity and fluency check | Sambalpuri sentence examples, negative constraints, and a final metacognitive self-verification checklist |

The adaptation is **not a transfer of Sylheti linguistic rules into Sambalpuri**. The language-specific rules, vocabulary, examples, and orthographic requirements must be grounded in Sambalpuri resources. The paper supplies the prompting methodology, not the Sambalpuri translations or grammar.

The paper also evaluates multiple prompting strategies and translation-quality measures. Those experiments are useful as a design reference for future Sambalpuri evaluation; they are **not results of this repository**.

## Project goals

1. Translate Standard Odia sentences into natural, everyday spoken Sambalpuri (Kosli).
2. Preserve the source meaning, context, intent, tense, aspect, politeness, and sentence boundaries.
3. Use documented Sambalpuri vocabulary and idiomatic expressions where appropriate.
4. Reduce source-language interference, especially in verb conjugation, negation, case marking, and sentence structure.
5. Maintain consistent Sambalpuri Roman-script spelling in the final output.
6. Make the linguistic knowledge and translation decisions inspectable and improvable through curated resources.
7. Establish a reproducible evaluation process with held-out examples and native-speaker review.

## Translation workflow

The intended workflow is a context-aware prompting pipeline. It is a **conceptual translation process**, not a claim that every stage is already automated in code.

```mermaid
flowchart TD
    A[Standard Odia input] --> B[Understand meaning, context, tense, aspect and register]
    B --> C[Apply Sambalpuri linguistic guidance]
    C --> D[Consult Odia–Sambalpuri vocabulary]
    D --> E[Use comparable verified sentence examples]
    E --> F[Generate candidate Sambalpuri translation]
    F --> G[Audit against negative constraints]
    G --> H[Check grammar, negation, fluency and Roman spelling]
    H --> I{All checks passed?}
    I -- No --> F
    I -- Yes --> J[Final Roman-script Sambalpuri output]
```

### Stage 1 — Understand the source

Identify the sentence meaning before translating. Determine the speaker, listener, context, intended register, tense, aspect, politeness, sentence type, and polarity. Resolve ambiguity using the surrounding context rather than translating each word independently.

### Stage 2 — Apply Sambalpuri linguistic guidance

Use the Sambalpuri grammar material for relevant constructions, including:

- Subject–Object–Verb (SOV) order and postpositions.
- Pronoun and possessive forms.
- Tense, aspect, person, number, and honorific verb forms.
- Verbal and non-verbal negation, including asymmetric negation.
- Nominal morphology, number marking, classifiers, and case stacking.
- Questions, conditions, commands, and sequential/converb constructions.
- Sambalpuri-appropriate terminal consonants and spelling.

A rule must be applied in context. Do not force a construction simply because it appears in a rule list.

### Stage 3 — Consult the vocabulary resource

Check the vocabulary comparison material for relevant nouns, verbs, pronouns, function words, and expressions. Prefer the Sambalpuri equivalent when the entry fits the sentence's meaning and context. Do not invent a dictionary entry or treat a contextually unsuitable mapping as authoritative.

### Stage 4 — Match sentence-level examples

Find the closest comparable Odia–Sambalpuri sentence pair. Use the examples to guide phrase structure, cadence, and conversational register. The examples are references, not templates to copy blindly.

### Stage 5 — Generate and verify

After generating a candidate translation, check it against the negative-constraints reference and the sentence examples. Review semantic fidelity, grammaticality, negation, case marking, register, and Roman spelling. Revise any sentence that still sounds like literal Standard Odia.

### Stage 6 — Return the target output

The current prompt specifies Roman script only, without explanations or alternative translations. It also specifies a one-line output preserving the source's sentence boundaries and appropriate punctuation.

## Repository contents

The following describes the files visible in the repository's current `main` branch. Use the filenames as they appear in the repository.

| File | Purpose |
|---|---|
| [`prompt.md`](prompt.md) | Main Standard Odia → Sambalpuri translation prompt. Defines the translator role, reference priority, naturalness requirements, grammar guidance, negative constraints, workflow, self-verification checklist, and output rules. |
| [`sambalpuri_grammar.py`](sambalpuri_grammar.py) | Python module containing structured Sambalpuri grammar information and methods for retrieving or formatting it for a prompt. |
| [`Odia-Sambalpuri Vocabulary Comparison - Odia-Sambalpuri Vocabulary Comparison.pdf`](<Odia-Sambalpuri Vocabulary Comparison - Odia-Sambalpuri Vocabulary Comparison.pdf>) | Bilingual vocabulary comparison material. Use the Sambalpuri equivalents and Roman forms where they fit the context. |
| [`Negative Constraints - Sheet1.pdf`](<Negative Constraints - Sheet1.pdf>) | Reference of Odia-influenced or otherwise unnatural forms, explanations, and preferred Sambalpuri alternatives. |
| [`sambalpuri_set2_new_40.xlsx`](sambalpuri_set2_new_40.xlsx) | Sentence-level Odia–Sambalpuri examples for studying natural phrasing and comparing candidate translations. |
| [`ground_truths.pdf`](ground_truths.pdf) | Additional ground-truth reference material included in the repository. Consult the file itself when selecting or validating reference translations. |
| [`README.md`](README.md) | Project documentation. |

### Important resource-name consistency note

The current files and the current `prompt.md` do not use fully consistent resource names:

- The repository contains the vocabulary comparison as a **PDF**, while `prompt.md` refers to a `.csv` filename.
- The repository contains `sambalpuri_set2_new_40.xlsx`, while `prompt.md` refers to `sambalpuri_set2_new_40.csv` in its reference-file section.
- The prompt's workflow also mentions **100 sentence examples**, although the visible repository filename indicates a 40-example set.

Before using the prompt, make sure the reference-file names and the number of examples in `prompt.md` match the files actually supplied to the model. If a 100-pair dataset is maintained separately, add it to the repository and document its exact filename and version. Do not silently substitute one dataset for another.

## Using the project

### 1. Clone the repository

```bash
git clone https://github.com/JellyCone1/sambalpuri-text-transformer.git
cd sambalpuri-text-transformer
```

### 2. Review the reference resources

Read `prompt.md` and make the resource-name corrections described above. Keep the vocabulary material, negative constraints, and sentence examples available to the model whenever you run a translation session.

### 3. Provide the prompt and reference files to an LLM

The current repository is prompt- and reference-driven. To use it manually:

1. Open `prompt.md` and provide its translation instructions to an LLM as the system or primary instruction prompt.
2. Attach or otherwise provide the vocabulary comparison, negative-constraints document, and relevant sentence examples in the same model context.
3. Supply the Standard Odia input sentence or passage in the input section.
4. Ask the model to follow the entire workflow and self-verification checklist before returning the translation.
5. Review the output, particularly for meaning preservation, regional appropriateness, and consistent Roman spelling.

For long documents, provide enough surrounding text to resolve references and ambiguous expressions. Avoid splitting sentences or paragraphs in ways that remove important context.

### 4. Example input format

```text
Odia: ତୁମେ କେମିତି ଅଛ?
```

The prompt currently specifies that the output should contain only the Sambalpuri translation in Roman script. The exact translation will depend on the linguistic references and the model used; this README does not prescribe a single ground-truth answer for the example.

### 5. Inspect the grammar resource programmatically

The grammar module can be imported directly:

```python
from sambalpuri_grammar import SambalpuriGrammar

grammar = SambalpuriGrammar()

# Retrieve the structured grammar data.
all_grammar = grammar.get_all_grammar()

# Produce a text representation intended for inclusion in an LLM prompt.
grammar_reference = grammar.format_for_prompt()
print(grammar_reference)
```

The module uses Python's standard-library typing definitions. No separate dependency installation is required merely to import this module. This does **not** invoke an LLM or perform a complete translation by itself.

## Sambalpuri grammar module

`sambalpuri_grammar.py` defines a `SambalpuriGrammar` class. When instantiated, it loads five structured areas:

| Data area | What it represents |
|---|---|
| `verb_conjugation` | Verb paradigms and examples across tense/aspect and affirmative/negative forms, including person, number, and honorific distinctions where represented. |
| `negation` | Negative particles, their syntactic environments, scope, and examples of verbal and non-verbal negation. |
| `nominal_morphology` | Nominal suffixes, number marking, classifiers, postpositions, honorific forms, and case stacking. |
| `pronoun_paradigms` | Attested personal and interrogative pronoun forms and case information. |
| `syntax` | Word order, postpositions, subordination, conditionals, converb constructions, and other syntactic notes. |

Two public methods expose this material:

- `get_all_grammar()` returns the five areas as a Python dictionary.
- `format_for_prompt()` returns a formatted text summary intended to be incorporated into an LLM prompt.

### Important distinction: grammar knowledge versus a translation engine

The grammar module is a **structured linguistic reference and prompt-support component**. It is not, by itself, a complete rule-based translator: it does not expose a general `translate()` function, perform source parsing, call a model, or guarantee that generated text follows every rule. The prompt and reference documents guide the LLM's translation behavior.

The grammar data also includes linguistic notation and dialect notes. Preserve the distinctions represented in the source material; do not assume every IPA-style form is a preferred user-facing Roman spelling. For final output, the current prompt prioritizes the Sambalpuri Roman spellings in the vocabulary resource.

## Translation and quality guidelines

The following principles summarize the intended behavior of the current prompt and supporting resources.

### Meaning before word order

Preserve the meaning, implication, tense, aspect, intent, and politeness of the Odia source. Sambalpuri sentence structure should be natural, even when it differs from the source structure.

### Prefer contextual Sambalpuri vocabulary

Use a dictionary mapping when its sense fits the sentence. Where the dictionary does not contain a suitable entry, use established Sambalpuri usage and avoid fabricating a supposedly verified mapping.

### Treat negative constraints as an error-detection layer

The negative-constraints document is intended to catch common Odia-influenced choices and suggest more natural alternatives. Apply it contextually: a string or suffix should not be rejected solely because its characters resemble a listed form. Check its grammatical role and intended meaning before revising it.

### Validate grammar in context

Pay special attention to:

- Tense and aspect distinctions.
- Person, number, and honorific agreement.
- Verbal versus non-verbal negation.
- Scope and placement of negation.
- Locative, genitive, dative, and ablative marking.
- Case stacking and nominal morphology.
- Yes/no and information-seeking questions.
- Commands, conditionals, and sequential actions.
- Consonant hardening and consistent Roman rendering.

### Use sentence examples as evidence, not as universal rules

The ground-truth examples help establish phrasing, cadence, and register. They may not cover every region, speaker, or context. When examples and a proposed rule appear to conflict, investigate the context and document the decision rather than blindly applying either one.

### Final self-verification

Before accepting a translation, check:

1. **Vocabulary:** Were core content words, pronouns, and function words checked against the vocabulary reference?
2. **Negative constraints:** Does the output contain a documented Odia-influenced form or banned construction that should be revised?
3. **Grammar and negation:** Are verb forms, asymmetric negation, case markers, and case-stacking constructions appropriate?
4. **Fluency and register:** Does the translation sound like natural Sambalpuri rather than word-for-word Coastal Odia?
5. **Converbs, questions, and hardening:** Are sequential actions, question marking, and terminal consonants represented appropriately?
6. **Script and spelling:** Is the result consistently Roman-script Sambalpuri, following the chosen spelling conventions?
7. **Faithfulness:** Has any meaning been added, omitted, weakened, or changed?

The checklist is a review aid, not a substitute for a native speaker's judgment.

## Evaluation plan

The current repository provides reference material, but the inspected branch does not contain a complete, reproducible benchmark runner or report of Sambalpuri translation scores. Any evaluation results should be generated and documented separately rather than inferred from the Sylheti paper.

A useful future evaluation protocol would include the following.

### 1. Build a held-out test set

Create a test set of Standard Odia sentences paired with native-reviewed Sambalpuri translations. Cover different sentence types and difficulty levels, such as:

- Simple statements and everyday conversations.
- Questions, commands, and requests.
- Present, past, future, habitual, and conditional constructions.
- Positive and negative sentences, including asymmetric negation contexts.
- Pronouns, honorifics, postpositions, and case stacking.
- Idioms, figurative language, and culturally specific expressions.
- Longer or multi-sentence passages requiring context.

Keep evaluation examples separate from the examples placed in the prompt. This reduces the risk of measuring memorization of the prompt's examples instead of translation generalization.

### 2. Compare prompting baselines

For a controlled experiment, compare the same model and test set under clearly defined conditions:

| Configuration | Description |
|---|---|
| Zero-shot | A concise Odia → Sambalpuri instruction without the project-specific linguistic references. |
| Few-shot | The base instruction plus a fixed number of Odia–Sambalpuri example pairs. |
| Grammar-aware | The instruction plus Sambalpuri grammar guidance. |
| Lexicon-aware | The instruction plus the vocabulary resource. |
| Full context-aware prompt | Grammar, lexicon, negative constraints, sentence examples, and authenticity/self-verification instructions. |

Keep model version, generation settings, input set, and output format consistent across conditions. Record the exact prompt version used for every run.

### 3. Measure translation quality

Possible automatic metrics include:

- **BLEU:** n-gram overlap with reference translations.
- **chrF / chrF++:** character n-gram similarity, useful when spelling and morphology affect token-level overlap.
- **METEOR:** a complementary metric that can account for stemming and synonym matches.

Automatic scores should not be treated as a complete measure of dialect authenticity. Romanization differences and legitimate Sambalpuri variants can lower overlap despite a good translation; conversely, a high-overlap output may still sound unnatural.

### 4. Conduct human evaluation

Ask multiple fluent Sambalpuri speakers to review anonymized outputs. A useful rubric should separately assess:

- **Adequacy:** whether the translation preserves the Odia source meaning.
- **Fluency:** whether the Sambalpuri is natural and grammatically acceptable.
- **Dialect authenticity:** whether vocabulary, morphology, and register are appropriate for the intended variety.
- **Error severity:** mistranslation, omission, addition, awkward phrasing, script/spelling errors, and source-language interference.

Record evaluator background and any relevant regional variety. Resolve disagreements through review rather than assuming that one speaker's preference defines all Sambalpuri usage.

### 5. Report results transparently

Publish the test-set size, data split, annotator protocol, model identifiers, prompts, generation settings, metric versions, and aggregate results. Include representative successes and failures. Do not report the Sylheti-CAP paper's metrics as Sambalpuri project results.

## Current scope and limitations

The repository should currently be understood as a **research prototype and prompt/resource collection**.

- **Translation direction:** The primary prompt covers Standard Odia → Sambalpuri. A reverse Sambalpuri → Odia direction is not established by the current prompt.
- **Model integration:** No model provider, API client, inference server, or model weights are specified in the inspected repository.
- **Execution interface:** The inspected root contains no documented command-line application, web interface, or HTTP API.
- **Automated evaluation:** No complete benchmark/evaluation script or published Sambalpuri scores are included in the inspected root.
- **Dataset size and naming:** The current visible sentence-pair workbook is named `sambalpuri_set2_new_40.xlsx`; prompt references should be synchronized with the actual file and its true pair count.
- **Vocabulary format:** The repository's vocabulary reference is a PDF, while the prompt currently names a CSV. The actual file format should be made consistent with the prompt and any future data-loading code.
- **Regional variation:** Sambalpuri usage varies by speaker and region. A single mapping or construction should not automatically be treated as universal.
- **Romanization:** The target prompt specifies Roman output, while some grammar material uses phonetic notation and the supporting vocabulary document includes its own Roman spellings. A documented, consistent transliteration convention is needed.
- **Human validation:** Prompt-based self-checking cannot replace review by fluent Sambalpuri speakers.
- **LLM variability:** Different models may interpret the same linguistic instructions differently. Results may change with model versions, context limits, and generation settings.

These limitations are also opportunities for future development.

## Roadmap

The following items are potential next steps, not claims about functionality already present.

- [ ] Synchronize all filenames, formats, and pair counts referenced in `prompt.md` with the repository assets.
- [ ] Establish a documented Sambalpuri Romanization convention and spelling guide.
- [ ] Add provenance, context, region/variety, and confidence notes to vocabulary and grammar entries.
- [ ] Consolidate the ground-truth examples into a versioned, machine-readable dataset with clear train/dev/test splits.
- [ ] Expand sentence coverage with native-speaker review, especially for negation, tense/aspect, honorifics, and complex syntax.
- [ ] Add a prompt builder that combines `prompt.md`, the selected grammar material, vocabulary entries, negative constraints, and relevant examples.
- [ ] Add a model adapter or configurable API integration while keeping credentials outside the repository.
- [ ] Build a reproducible evaluation harness for BLEU, chrF, METEOR, and structured human evaluation.
- [ ] Compare zero-shot, few-shot, grammar-aware, lexicon-aware, and full context-aware prompting.
- [ ] Track prompt, resource, and dataset versions alongside every evaluation run.
- [ ] Consider a review interface for native speakers to annotate, correct, and approve candidate translations.

## Contributing

Contributions that improve linguistic accuracy and reproducibility are especially valuable.

### Linguistic contributions

When proposing a new vocabulary mapping or grammar rule:

1. Provide the Standard Odia form and the proposed Sambalpuri equivalent.
2. Include a sentence showing the intended meaning and grammatical context.
3. Add a Roman form consistent with the project's spelling convention.
4. Record the source, speaker review, and regional variety where known.
5. Distinguish attested forms from hypotheses or model-generated suggestions.
6. Check that the proposal does not conflict with an existing entry or negative constraint.

### Dataset contributions

For new sentence pairs, preserve the source meaning and include enough context to interpret pronouns, omitted subjects, tense, aspect, and register. Prefer human-verified Sambalpuri translations. Keep test data separate from prompt examples and identify the provenance of each pair.

### Code and documentation contributions

- Keep grammar data structured and explain the linguistic motivation for changes.
- Add tests when introducing executable behavior.
- Avoid presenting prompt instructions as deterministic guarantees.
- Update the README whenever repository files, formats, or supported workflows change.
- Do not commit API keys, access tokens, or private data.

## Research reference

**Primary methodological reference**

Prama, Tabia Tanzin, Christopher M. Danforth, and Peter Sheridan Dodds. (2025). “LLMs for Low-Resource Dialect Translation Using Context-Aware Prompting: A Case Study on Sylheti.” *Proceedings of the Second Workshop on Bangla Language Processing (BLP-2025)*, 292–308. [ACL Anthology](https://aclanthology.org/2025.banglalp-1.24/). [https://doi.org/10.18653/v1/2025.banglalp-1.24](https://doi.org/10.18653/v1/2025.banglalp-1.24).

The paper's Sylheti-CAP framework is cited as the methodological foundation for this Sambalpuri adaptation. Sambalpuri linguistic content should be sourced from the Sambalpuri references and reviewed independently.

## Repository

[https://github.com/JellyCone1/sambalpuri-text-transformer](https://github.com/JellyCone1/sambalpuri-text-transformer)
