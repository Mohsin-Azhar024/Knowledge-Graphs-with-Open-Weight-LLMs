# Knowledge Graphs from Scientific Articles with Open-Weight LLMs

![Project picture](Gemini_Generated_Image_bc17b9b20ddc33e0.jpeg)

**Can small, open AI models read scientific articles and turn them into structured, machine-readable knowledge?**
This project measures it: two open-weight language models, five research articles, 280 answers checked against the source text.

**[Open live demo](https://mohsin-azhar024.github.io/Portfolio-Moshin-Azhar/demo-knowledge-graphs.html)** (project results, runs in the browser)

*Master's project in "Linked Open Data and Knowledge Graphs", M.Sc. Digital Sciences, TH Köln, winter semester 2026/27. Work in progress: the experiments are finished, the final presentation and report follow in early 2027.*

## Results at a glance

| | llama3.1:8b | gemma3:12b |
|---|---|---|
| Generation time for 5 articles | 21.1 min | 24.3 min |
| Valid ontology | yes, 422 triples | yes, 341 triples |
| Right answers when the article contains the answer | 32 of 105 (30 %) | **54 of 105 (51 %)** |
| Right answers when the article does not contain it | **33 of 35 (94 %)** | 25 of 35 (71 %) |
| Knowledge graph triples, all 5 articles | 51 | 47 |

**What this shows**

- Both models run the whole pipeline on a free cloud GPU in under 30 minutes each.
- There is a trade-off, not a winner: gemma3:12b answers more questions correctly, llama3.1:8b is more careful and rarely invents an answer.
- Building the ontology works. The knowledge graph step is still fragile: gemma3:12b produced no triples for three of the five articles.

![Judge labels per model](fig_judge_labels.png)

![Knowledge graph triples per article and model](fig_kg_triples.png)

## How it works

```mermaid
flowchart LR
    Q[28 competency questions] --> O[Ontology<br/>RDF/XML, extends PROV-O]
    A[Scientific articles] --> R[RAG answers<br/>one per question and article]
    Q --> R
    R --> N[Named entity extraction]
    O --> N
    N --> K[Knowledge graph<br/>RDF/Turtle]
    R --> E[Evaluation<br/>LLM judge and hand labels]
```

1. **Ontology:** the model derives concepts and relations from 28 competency questions and writes an ontology.
2. **Answers:** for each question, the four most relevant text chunks of an article are retrieved and the model answers from them (retrieval-augmented generation).
3. **Entities:** the model extracts named entities that belong to the concepts of the ontology.
4. **Knowledge graph:** the entities are written as RDF triples with rdflib.
5. **Evaluation:** a third model scores every answer against passages of the article, and I labelled a blind sample by hand.

## See a real output

The model read an article on deep learning for biodiversity monitoring and produced triples such as:

```turtle
@prefix dlprov: <https://w3id.org/dlprov#> .

dlprov:AdamW a dlprov:OptimizationTechnique .
dlprov:Batch_size a dlprov:Hyperparameter .
dlprov:GPU_accelerator a dlprov:HardwareResource .
dlprov:Gaussian_noise a dlprov:DataAugmentationTechnique .
```

These are unedited lines from the output of llama3.1:8b for one article.

## Can the AI judge be trusted?

The judge (mistral-nemo) gave the same label as I did for 22 of 30 answers (73 %, Cohen's kappa 0.52). That is enough to see large differences between models, but not to trust single labels.

## Limits

Five articles, two models, one run each. 25 of the 140 ground-truth rows were checked by hand, the others by script. The quality of the knowledge graphs was looked at by example only.

## Technologies

Python, Ollama, llama3.1:8b, gemma3:12b, mistral-nemo, retrieval-augmented generation, sentence embeddings (all-MiniLM-L12-v2), RDF, OWL, PROV-O, Turtle, rdflib, pytest, Kaggle GPU notebooks

## Source and attribution

The pipeline re-implements the approach of Kommineni, König-Ries and Samuel, *From human experts to machines: An LLM supported approach to ontology and knowledge graph construction* ([arXiv:2403.08345](https://arxiv.org/abs/2403.08345)). Prompts and competency questions come from the [authors' repository](https://github.com/fusion-jena/automatic-KG-creation-with-LLM) (Apache-2.0). The code was written with the help of an AI assistant; the design, the experiments and the hand labels are mine.

This page presents the project and its results. The full source code is available on request while the course is running.

## Contact

**Malik Mohsin Azhar**, M.Sc. Digital Sciences, TH Köln
[malikmohsinazhar@gmail.com](mailto:malikmohsinazhar@gmail.com) | [GitHub](https://github.com/Mohsin-Azhar024) | [Portfolio](https://mohsin-azhar024.github.io/Portfolio-Moshin-Azhar/)
