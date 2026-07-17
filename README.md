# buddhist-domain-tagging

BERT-based multi-label classifiers that tag Tibetan-English translation pairs by subject domain —
from a coarse Buddhist/non-Buddhist split up to fine-grained topics (deities, practices, lineages,
text genres, etc.). Built to support domain tagging for retrieval-augmented translation: knowing a
segment's domain lets a translation system retrieve more relevant reference material.

Each classifier fine-tunes `bert-large-cased` (or a custom-tokenized `bert-base`) as a multi-label
sequence classifier over one of several label schemes and data sources:

- `BertTagClassifier.ipynb` — the main classifier, trained on
  [`billingsmoore/tagged-tibetan-to-english-translation-dataset`](https://huggingface.co/datasets/billingsmoore/tagged-tibetan-to-english-translation-dataset)
  (Lotsawa House translations tagged by topic, genre, origin, and author)
- `BertTagTokenizer.ipynb` — custom tokenizer training/adaptation for Tibetan-input variants
- `OPBertTagClassifier.ipynb` — trained on the full OpenPecha label set
- `BinLabOPBertTagClassifier.ipynb` — binary Buddhist / Non-Buddhist classification
- `CollapsedLabOPBertTagClassifier.ipynb` — a collapsed/coarser OpenPecha label set
- `LHSingleBertTagClassifier.ipynb` — single-label variant on Lotsawa House data
- `*_label_mapping.json` — the label vocabularies used by each classifier variant
- `tibetan_tokenizer/` — a custom-trained tokenizer vocabulary for Tibetan input

No trained model weights are included here — training writes to local `output_dir`s (e.g.
`op-bert-classifier`, `en-lh-lg-bert-classifier`) that were never published, so only the training
code and label mappings survive.
